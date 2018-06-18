# Bootstrap notify view helper

> Bootstrap Notify helps to turn standard bootstrap alerts into "growl" like notifications.

[http://bootstrap-notify.remabledesigns.com/](http://bootstrap-notify.remabledesigns.com/)

The `Bootstrap notify view helper` extends [Zend's FlashMessenger view helper](https://docs.zendframework.com/zend-mvc-plugin-flashmessenger/flash-messenger-view-helper/) in order to render "growl" like notifications on your application.

## Installation

Download `bootstrap-notify.min.js` into your `public/js` folder:
* Bootstrap3 - From the original developer's repository @ https://github.com/mouse0270/bootstrap-notify/releases;
* Bootstrap4 - There's a pending pull request to add BS4 support, in the meantime you can get it from https://github.com/jasonsperske/bootstrap-notify/tree/bs-4.0-support.

## Configuration

ZFUtils includes a default configuration for Bootstrap Notify's behaviour, if you want to customize it, just create an array as follow in one of your own application module's configuration and make sure it's loaded after ZFUtils, so your configuration overrides the default one:
```php
  'zfutils' => [
    'bootstrap_notify' => [
      'options'  => [
      ],
      'settings' => [
      ],
    ],
  ],
```
For reference:
* [Bootstrap Notify's options](http://bootstrap-notify.remabledesigns.com/#documentation-options);
* [Bootstrap Notify's settings](http://bootstrap-notify.remabledesigns.com/#documentation-settings).

## Usage

In your controllers add messages using the `flashMessenger` controller plugin, ex.:
```php
public function loginAction()
{
    (...)
    // If login succeeded
    $this->flashMessenger()->addSuccessMessage('Welcome!');
    (...)

    // else login error
    $this->flashMessenger()->addErrorMessage('Invalid credentials.');
    (...)    
}
```


Load Bootstrap Notify's JS in your `layout.phtml` or some `views` if you only want to use it on a few selected `actions`, ex.:
```php
<!-- Scripts -->
<?= $this->headScript()
         ->prependFile($this->basePath('js/bootstrap-notify.min.js'))
         ->prependFile($this->basePath('js/bootstrap.min.js'))
         ->prependFile($this->basePath('js/jquery.min.js'))
?>
```

Call the `View Helper` where you want the notifications to show up:
```php
<?php // Notifications ?>
<?= $this->bootstrapNotify()->render('success'); ?>
<?= $this->bootstrapNotify()->render('info'); ?>
<?= $this->bootstrapNotify()->render('warning'); ?>
<?= $this->bootstrapNotify()->render('default'); ?>
<?= $this->bootstrapNotify()->render('error'); ?>
```

## Demo

With default Bootstrap 4 styles in place this is what the `view helper` notifications will look like:

![Bootstrap Notifiy view helper demo](https://raw.githubusercontent.com/wiki/rolandoisidoro/zf-utils/img/bootstrap-notify/boostrap-notify.png)