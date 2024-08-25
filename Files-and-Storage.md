
- [Copy file or all files from a folder](#copy-file-or-all-files-from-a-folder)
- [Preserve uploaded file names in Laravel](#preserve-uploaded-file-names-in-laravel)





## Copy file or all files from a folder

You can use the `readStream` and `writeStream` to copy a file (or all files from a folder) from one disk to another keeping the memory usage low.

```php
    // List all the files from a folder
    $files = Storage::disk('origin')->allFiles('/from-folder-name');
     
    // Using normal get and put (the whole file string at once)
    foreach($files as $file) {
        Storage::disk('destination')->put(
            "optional-folder-name" . basename($file),
            Storage::disk('origin')->get($file)
        );
    }
     
    // Best: using Streams to keep memory usage low (good for large files)
    foreach ($files as $file) {
        Storage::disk('destination')->writeStream(
            "optional-folder-name" . basename($file),
            Storage::disk('origin')->readStream($file)
        ); 
    }
```

## Preserve uploaded file names in Laravel

```php
$request->file('upload')->storeAs('uploads', $request->file('upload')->getClientOriginalName())
```


