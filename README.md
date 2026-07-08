# Laravel E-Commerce SSLCommerz Integration Guide

এই টিউটোরিয়ালটিতে দেখানো হয়েছে কীভাবে একটি Laravel e-commerce ওয়েবসাইটে SSLCommerz payment gateway যুক্ত করতে হয়। এটি step-by-step ফলো করলে আপনি খুব সহজেই database setup থেকে শুরু করে payment processing পর্যন্ত পুরো সিস্টেমটি তৈরি করতে পারবেন।

---

## Step 1: Database Setup

Payment gateway নিয়ে কাজ করার আগে আমাদের ডাটাবেসে order এবং payment এর রেকর্ড রাখার জন্য table তৈরি করতে হবে।

### 1. Orders Table
পেমেন্ট করার আগেই কাস্টমারের অর্ডারের ডাটা সেভ করার জন্য একটি `orders` table দরকার।

**Terminal এ কমান্ড রান করুন:**
```bash
php artisan make:migration create_orders_table
```

**Migration ফাইলে নিচের কলামগুলো অ্যাড করুন:**
```php
Schema::create('orders', function (Blueprint $table) {
    $table->id();
    $table->string('order_number')->unique(); // SSLCommerz transaction ID এর জন্য লাগবে
    $table->foreignId('user_id')->nullable()->constrained()->nullOnDelete();
    $table->decimal('subtotal', 12, 2);
    $table->decimal('shipping_cost', 12, 2);
    $table->decimal('total', 12, 2); // এই amount টাই SSLCommerz এ যাবে
    $table->enum('status', ['pending','confirmed','processing','shipped','delivered','cancelled','returned'])->default('pending');
    $table->enum('payment_method', ['cod','bkash','nagad','rocket','sslcommerz','card','bank'])->default('cod');
    
    // Customer Info (SSLCommerz এর জন্য বাধ্যতামূলক)
    $table->string('customer_name');
    $table->string('customer_phone'); // Phone number
    $table->text('shipping_address');
    $table->timestamps();
});
```

### 2. Payments Table
একটি ই-কমার্সে `orders` এবং `payments` table আলাদা রাখাটা best practice. এতে transaction status এবং payment method সুন্দরভাবে ট্র্যাক করা যায়।

**Terminal এ কমান্ড রান করুন:**
```bash
php artisan make:migration create_payments_table
```

**Migration ফাইলে নিচের কলামগুলো অ্যাড করুন:**
```php
Schema::create('payments', function (Blueprint $table) {
    $table->id();
    $table->foreignId('order_id')->constrained()->cascadeOnDelete();
    $table->string('payment_number', 32)->unique();
    $table->decimal('amount', 12, 2);
    $table->string('payment_method'); // sslcommerz, cod ইত্যাদি
    $table->string('status')->default('pending'); // success, failed, cancelled
    $table->string('gateway_transaction_id')->nullable(); // SSL এর bank_tran_id
    $table->string('currency', 10)->default('BDT'); // Currency BDT
    $table->timestamp('paid_at')->nullable();
    $table->timestamps();
});
```
ডাটাবেস মাইগ্রেশন রান করতে ভুলবেন না: `php artisan migrate`

---

## Step 2: Checkout Flow and Data Collection

SSLCommerz payment initiate করার জন্য কিছু basic ডাটা অবশ্যই লাগে:
1. **Total Amount:** কত টাকা পে করতে হবে।
2. **Transaction ID:** একটি unique order বা invoice নম্বর।
3. **Customer Name:** কাস্টমারের নাম।
4. **Customer Phone:** কাস্টমারের ফোন নম্বর।

**Checkout Form:**
আপনার blade file (checkout page) এর form থেকে মূলত এই ডাটাগুলো controller এ আসবে:
- `fullName`
- `phone`
- `address`
- `cart_data`

---

## Step 3: SSLCommerz Package Installation

কাজ সহজ করার জন্য আমরা `raziul/sslcommerz-laravel` প্যাকেজটি ব্যবহার করবো।

**Terminal এ কমান্ড রান করুন:**
```bash
composer require raziul/sslcommerz-laravel
```

**Environment (.env) Setup:**
`.env` ফাইলে sandbox (testing) credentials অ্যাড করুন:
```env
SSLC_SANDBOX=true
SSLC_STORE_ID=your_store_id
SSLC_STORE_PASSWORD=your_store_password
SSLC_STORE_CURRENCY='BDT'
```

---

## Step 4: Checkout Controller Setup

আপনার `CheckoutController@store` method এ শুধুমাত্র অর্ডারের ডাটা সেভ করবেন। যদি user `sslcommerz` সিলেক্ট করে, তাহলে তাকে payment route-এ redirect করে দেবেন।

**CheckoutController এ কোড আপডেট করুন:**
```php
public function store(Request $request)
{
    // ... Validation এবং অর্ডারের ডাটাবেস এ সেভ করার কোড ...
    $order = Order::create([ ... ]);

    // যদি পেমেন্ট মেথড SSLCommerz হয়, তাহলে Payment Controller এ পাঠিয়ে দিন
    if ($request->payment_method == 'sslcommerz') {
        return redirect()->route('sslcommerz.pay', $order->order_number);
    }

    // অন্যথায় সাধারণ সাকসেস পেজ (যেমন: Cash on Delivery)
    return redirect()->route('checkout.success', $order->id)->with('clear_cart', true);
}
```

---

## Step 5: Processing Payment in Dedicated Controller

কোড সুন্দরভাবে গুছিয়ে রাখার জন্য আমরা `Payment` ফোল্ডারের ভেতর একটি আলাদা Controller তৈরি করবো, যার নাম `SslCommerzPaymentController`।

**1. Routes তৈরি করা:**
`routes/web.php` ফাইলে নিচের রাউটগুলো যুক্ত করুন:
```php
use App\Http\Controllers\Frontend\Payment\SslCommerzController;

// Payment Initiate Route
Route::get('/payment/sslcommerz/{orderNumber}', [SslCommerzController::class, 'pay'])->name('sslcommerz.pay');

// SSLCommerz Callbacks
Route::post('/sslcommerz/success', [SslCommerzController::class, 'success'])->name('sslc.success');
Route::post('/sslcommerz/failure', [SslCommerzController::class, 'failure'])->name('sslc.failure');
Route::post('/sslcommerz/cancel', [SslCommerzController::class, 'cancel'])->name('sslc.cancel');
Route::post('/sslcommerz/ipn', [SslCommerzController::class, 'ipn'])->name('sslc.ipn');
```
> [!WARNING]
> মনে রাখবেন, `bootstrap/app.php` বা `VerifyCsrfToken` থেকে এই Callback রাউটগুলোর CSRF protection অফ রাখতে হবে, নাহলে 419 error আসবে!

**2. SslCommerzController তৈরি করা:**

এই Controller এ Payment initiate করা এবং Response (Success/Fail) হ্যান্ডেল করা হবে।

```php
namespace App\Http\Controllers\Frontend\Payment;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use \Raziul\Sslcommerz\Facades\Sslcommerz;
use App\Models\Order;
use App\Models\Payment;

class SslCommerzController extends Controller
{
    // পেমেন্ট শুরু করার মেথড
    public function pay($orderNumber)
    {
        $order = Order::where('order_number', $orderNumber)->firstOrFail();

        $response = Sslcommerz::setOrder(
                $order->total,                   // Total amount
                $order->order_number,            // Unique order number
                'E-commerce Products'            // Product category
            )
            ->setCustomer(
                $order->customer_name,           // Customer name
                'test@test.com',                 // Email 
                $order->customer_phone           // Phone number
            )
            ->setShippingInfo(
                1,                               // Item quantity
                $order->shipping_address         // Customer address
            )
            ->makePayment();

        if ($response->success()) {
            return redirect($response->gatewayPageURL());
        }

        return redirect()->route('home')->with('error', 'Payment gateway failed to initialize.');
    }

    // পেমেন্ট সফল হওয়ার মেথড
    public function success(Request $request)
    {
        $transactionId = $request->input('tran_id');
        $amount = $request->input('amount');

        // Security Validation
        $isValid = Sslcommerz::validatePayment($request->all(), $transactionId, $amount);

        if ($isValid) {
            $order = Order::where('order_number', $transactionId)->first();
            
            if ($order) {
                $order->update(['status' => 'confirmed']);

                Payment::create([
                    'order_id' => $order->id,
                    'payment_number' => 'PAY-' . uniqid(),
                    'amount' => $amount,
                    'payment_method' => $request->input('card_type') ?? 'sslcommerz',
                    'status' => 'success',
                    'gateway_transaction_id' => $request->input('bank_tran_id'),
                    'paid_at' => now(),
                ]);

                return redirect()->route('checkout.success', $order->id)->with('success', 'Payment successful!');
            }
        }
        
        return redirect()->route('home')->with('error', 'Payment validation failed.');
    }

    // পেমেন্ট ফেইল হওয়ার মেথড
    public function failure(Request $request)
    {
        Order::where('order_number', $request->input('tran_id'))->update(['status' => 'failed']);
        return redirect()->route('home')->with('error', 'Payment failed.');
    }

    // পেমেন্ট ক্যান্সেল হওয়ার মেথড
    public function cancel(Request $request)
    {
        Order::where('order_number', $request->input('tran_id'))->update(['status' => 'cancelled']);
        return redirect()->route('home')->with('error', 'Payment was cancelled.');
    }

    // IPN (Instant Payment Notification) মেথড
    public function ipn(Request $request)
    {
        // SSLCommerz থেকে IPN রিকোয়েস্ট হ্যান্ডেল করার জন্য
        return response()->json(['status' => 'success']);
    }
}
```

---

এই গাইডটি ফলো করে আপনি খুব সহজেই আপনার প্রজেক্টের Checkout সিস্টেমের সাথে SSLCommerz পেমেন্ট গেটওয়ে যুক্ত করতে পারবেন। হ্যাপি কোডিং!
