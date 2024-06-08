## Scroll to the First Error Message with Livewire 3.x


When submitting a form with Livewire, you probably want to render out some error messages and show them to your user. A nice enhancement is automatically scrolling to the first error message on the page.

First, make sure that the element that renders the error message has some sort of "marker" class or data attribute that marks it as an error message.

```php
@error('name')
    <p class="error-message text-danger-red">
        {{ $message }}
    </p>
@enderror
```

Now inside of a <script> tag, you can write the following code.


```php
Livewire.hook('commit', ({ succeed }) => {
    succeed(() => {
        setTimeout(() => {
            const firstErrorMessage = document.querySelector('.error-message')

            if (firstErrorMessage !== null) {
                firstErrorMessage.scrollIntoView({ block: 'center', inline: 'center' })
            }
        }, 0)
    })
}) 
```

Using [Livewire's JavaScript API](https://livewire.laravel.com/docs/javascript) you can hook into the lifecycle of a request. The [commit](https://livewire.laravel.com/docs/javascript#commit-hooks) hook can be used to do something during the lifecycle of a single commit.

A callback provided to the succeed() function will be invoked once the commit has been processed by Livewire. Then on the next tick in the event loop, you can check for an error message element and scroll it into view.

If you're using Alpine, you can place this piece of code into the init() method or x-init directive and instead of calling setTimeout with a duration of 0, use the $nextTick magic method which has the same outcome.

```php
<form x-data="{
    init() {
        Livewire.hook('commit', ({ succeed }) => {
            succeed(() => {
                this.$nextTick(() => {
                    const firstErrorMessage = document.querySelector('.error-message')

                    if (firstErrorMessage !== null) {
                        firstErrorMessage.scrollIntoView({ block: 'center', inline: 'center' })
                    }
                })
            })
        })
    }
}">
```


## Alternate Method Scroll to the First Error Message with Livewire 3.x

From: 
[https://www.amitmerchant.com/scroll-to-validation-error-in-laravel-using-alpinejs/](https://www.amitmerchant.com/scroll-to-validation-error-in-laravel-using-alpinejs/)

So, what you can do is, you can add a x-init directive on the error message container and then call a method that will scroll the page to the error message container if the error message container is visible on the page.

@error('name')
    <div 
        class="alert alert-danger"
        x-init="$el.closest('form').scrollIntoView()"
    >
        {{ $message }}
    </div>
@enderror
COPY
The code in the x-init directive will scroll the page to the nearest form element if the error message container is visible on the page. This way, the user will be able to see all the validation errors even if they are not in the viewport.