
## Specify what to do if a scheduled task fails or succeeds

You can specify what to do if a scheduled task fails or succeeds.

```php
    $schedule->command('emails:send')
            ->daily()
            ->onSuccess(function () {
                // The task succeeded
            })
            ->onFailure(function () {
                // The task failed 
            });
```


## Perform Action when Job has failed

In some cases, we want to perform some action when job has failed. For example, send an email or a notification.

For this purpose, we can use `failed()` method in the job class, just like the `handle()` method:

```php
    namespace App\Jobs\Invoice;
    use Illuminate\Bus\Batchable;
    use Illuminate\Bus\Queueable;
    use Illuminate\Queue\SerializesModels;
    use Illuminate\Queue\InteractsWithQueue;
    use Illuminate\Contracts\Queue\ShouldQueue;
    use Illuminate\Foundation\Bus\Dispatchable;
    use Throwable;
     
    class CalculateSingleConsignment implements ShouldQueue
    {
        use Batchable, Dispatchable, InteractsWithQueue, Queueable, SerializesModels;
     
        // ... __construct() method, handle() method, etc.
     
        public function failed(Throwable $exception)
        {
            // Perform any action here when job has failed
         } 
    }
```




### Schedule Laravel job based on time zone

Do you know you can schedule laravel job based on time zone

Setting Timezone for One Command:

```php
    $schedule->command('reportg:generate')
             ->timezone('America/New_York') 
             ->at('2:00');
```

If you are repeatedly assigning the same timezone to all of your schedule tasks, you may wish to define a `scheduleTimezone` method in you `app\Console\Kernel` class:

```php
    protected function scheduleTimezone()
    {
         return 'America/Chicago'; 
    }
```
