
# Mail


## Preview Mailables

If you use Mailables to send email, you can preview the result without sending, directly in your browser. Just return a Mailable as route result:

```php
    Route::get('/mailable', function () {
        $invoice = App\Invoice::find(1);
        return new App\Mail\InvoicePaid($invoice); 
    });
```

## Preview Mail without Mailables

You can also preview your email without Mailables. For instance, when you are creating notification, you can specify the markdown that may be use for your mail notification.

```php
    use Illuminate\Notifications\Messages\MailMessage;
     
    Route::get('/mailable', function () {
        $invoice = App\Invoice::find(1);
        return (new MailMessage)->markdown('emails.invoice-paid', compact('invoice'));    
    });
```
You may also use other methods provided by `MailMessage` object such as `view` and others.

# Set conditional object properties

You can use the `when()` or `unless()` methods in your MailMessage notifications to set conditional object properties like a call to action.

```php
    class InvoicePaid extends Notification
    {
        public function toMail(User $user)
        {
            return (new MailMessage)
                ->success()
                ->line('We\'ve received your payment')
                ->when($user->isOnMonthlyPaymentPlan(), function (MailMessage $message) {
                    $message->action('Save 20% by paying yearly', route('account.billing'));
                })
                ->line('Thank you for using Unlock.sh');
        } 
    }
```



