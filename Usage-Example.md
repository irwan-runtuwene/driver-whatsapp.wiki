To install please use

`composer require irwan-runtuwene/driver-whatsapp`

In the controller add

```
use BotMan\Drivers\Whatsapp\WhatsappDriver;

...

$config = [
  'whatsapp' => [
    url' => env('WHATSAPP_PARTNER', 'https://YOUR_WABA_IP/api/v1'),
    'token' => 'YOUR TOKEN'
  ];

DriverManager::loadDriver(\BotMan\Drivers\Whatsapp\WhatsappDriver::class);

$botman = BotManFactory::create($config);
```

for sending direct text message you can use

`$this->say("YOUR MESSAGE");`

or using default text conversation
```
$this->ask("YOUR QUESTION", function (BotAnswer $answer) {
  ...
});
```

for sending buttons as quick reply action you can use

```
use BotMan\Drivers\Whatsapp\Extensions\ElementButton;
use BotMan\Drivers\Whatsapp\Extensions\ButtonTemplate
...

$buttons = array(
  ElementButton::create('BUTTON ID 1', 'BUTTON TITLE 1'),
  ElementButton::create('BUTTON ID 2', 'BUTTON TITLE 2'),
);

$question = ButtonTemplate::create("QUESTION TEXT")->addButtons($buttons);

$this->ask($question, function (BotAnswer $answer) {
                
    switch ($answer->getText()) {
      case "BUTTON TITLE 1":
        $this->action1();
        break;
      case "BUTTON TITLE 2":
        $this->action2();
        break;
      default:
        $this->someFunction();
        break;
  }
});
```
