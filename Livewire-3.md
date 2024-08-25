[<= Back](https://github.com/EightMinusEight/php-notes/wiki)

- [Livewire 3](#livewire-3)
      - [Sharing additional data with the view](#sharing-additional-data-with-the-view)
      - [Using Computed Properties with a cache](#using-computed-properties-with-a-cache)



# Livewire 3











#### Sharing additional data with the view

The difference between public properties and passing data in the render method is that public properties can be adjusted by the user, data passed with 'with' does not.


```php
<?php
 
namespace App\Livewire;
 
use Illuminate\Support\Facades\Auth;
use Livewire\Component;
 
class CreatePost extends Component
{
    public $title;
 
    public function render()
    {
        return view('livewire.create-post')->with([
            'author' => Auth::user()->name,
        ]);
    }
}
```




#### Using Computed Properties with a cache

```PHP
#[Computed(cache: true, key: 'home-recent')]
public function recent(): Collection
{
    return Article::active()
        ->latest()
        ->limit(6)
        ->get();
}
```

With this in place, you can now clear using the key like this:

`Cache::forget('home-recent');`








