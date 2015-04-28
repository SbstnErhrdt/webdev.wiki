# jpegoptim
Use the [jpegoptim](https://github.com/tjko/jpegoptim) algorithm for Jpeg-images recursive to all files in the current folders and in all subfolders.
For example in the wordpress uploads folder
```
cd /PATH/TO/WORDPRESS/wp-content/uploads
find . -iname '*.jpg' -exec jpegoptim --max=95 --strip-all --preserve --totals {} \;
```
## Parameters
* quality 95%: `--max=95` 
* remove all unnescessary imagedata `--stripe-all`
* preserve the change of the timestamp `--preserve`
* show the total compression `--totals`