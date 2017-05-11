# Adding a build tasks

This is a simple recipe that explains how to add a build task and make it execute before you deploy task.

End product:
 
```ruby
StraightLine.configure do |config|
    config.add 'provision', :shell, './scripts/provision.sh'
    config.add 'build', :shell, 'composer install'
    config.add 'deploy', :shell, './scripts/deploy.sh', before: 'build'
end
```

To test this recipe get started with the [PHP Starter](https://github.com/chrisUsick/straightline-php-starter).  This build task will use composer to install dependencies. You can download composer here: https://getcomposer.org/download/. The [Installation Instructions](https://getcomposer.org/doc/00-intro.md#installation-windows) will help you install it globally, which is required for this recipe.  

Next, add a `composer.json` file:

```json
{
    "config": {
        "vendor-dir": "web/vendor"
    },
    "require": {
        "twbs/bootstrap":"4.0.0-alpha-6"
    }
}
```

Now modify your `StraightLine.configure` block found in your `Rakefile` to look like the one above.

Lastly modify `web/index.php` to use the bootstrap starter template:

```php
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <!-- The above 3 meta tags *must* come first in the head; any other head content must come *after* these tags -->
    <title>Bootstrap 101 Template</title>

    <!-- Bootstrap -->
    <link href="/vendor/twbs/bootstrap/dist/css/bootstrap.min.css" rel="stylesheet">

    <!-- HTML5 shim and Respond.js for IE8 support of HTML5 elements and media queries -->
    <!-- WARNING: Respond.js doesn't work if you view the page via file:// -->
    <!--[if lt IE 9]>
      <script src="https://oss.maxcdn.com/html5shiv/3.7.3/html5shiv.min.js"></script>
      <script src="https://oss.maxcdn.com/respond/1.4.2/respond.min.js"></script>
    <![endif]-->
  </head>
  <body>
    <h1>Hello, world!</h1>
    <button type="button" class="btn btn-lg btn-primary">Press me!</button>
    <!-- jQuery (necessary for Bootstrap's JavaScript plugins) -->
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.4/jquery.min.js"></script>
    <!-- Include all compiled plugins (below), or include individual files as needed -->
    <script src="/vendor/twbs/bootstrap/dist/js/bootstrap.min.js"></script>
  </body>
</html>
```

Now run `rake sl:deploy IP=<ip of your vagrant box>` and navigate to `http://<ip of your vagrant box>/index.php` and you should see a bootstrap styled button.
