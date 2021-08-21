## Simple bot ## 
```php
<?php
include 'tgLib.php';

const TOKEN = '995442052:AAHRIMxoAPt_pAc2XD_1rjU3LM8Tv3bVsKw'; //EXAMPLE OF TOKEN, IT DOES NOT WORKS
$bot = new tgBot(TOKEN);
$data = json_decode(file_get_contents('php://input'),true);
if (!$data) die('ok');
$text = $data['message']['text'];
$chat = $data['message']['chat']['id'];
if ($text != null && isset($text))
   $bot->reply($chat, $text);
exit('ok');
?>
```

## Sending inline keyboard and work with inline buttons ## 
```php
<?php
include 'tgLib.php';

const TOKEN = '995442052:AAHRIMxoAPt_pAc2XD_1rjU3LM8Tv3bVsKw'; //EXAMPLE OF TOKEN, IT DOES NOT WORKS
$bot = new tgBot(TOKEN);
$data = json_decode(file_get_contents('php://input'),true);
if (!$data) die('ok');

if (!$data['callback_query']) {
  $text = $data['message']['text'];
  $textArr = explode (' ', $text); //for finding commands and arguments f.e.
  $chat = $data['message']['chat']['id'];
}
if ($text != null && isset($text))
  switch ($textArr[0]) //better than if-else conditions
  {
    case '/start':
      $bot->reply($chat, "*Hello!*\nI'm Telegram bot.");
      break;
    case '/inlinebuttons':
      $rawButtons =
      [
        [
          $bot->inlineButton("First Button", "Button1"),
          $bot->inlineButton("Second Button", "Button2")
        ],
        [
          $bot->inlineButton("Third Button", "Button3")
        ],
        [
          $bot->inlineButton("Test 1", "cbTest1"),
          $bot->inlineButton("Test 2", "cbTest2"),
          $bot->inlineButton("Test 3", "cbTest3")
        ]
      ];
      $buttons = $bot->keyboardMakeup ('inline_keyboard', $rawButtons);
      $bot->reply($chat,"**Click the buttons!**", $buttons);
      break;
    default:
      exit('ok');
      break;
  }
if ($data['callback_query'])
{
  $button_callback = $data['callback_query']['data'];
  $chat = $data['callback_query']['message']['chat']['id'];
  $message_id = $data['callback_query']['message']['message_id']; //maybe for someone it will be useful
  $cbqID = $data['callback_query']['id'];
  switch ($button_callback) {
    case 'Button1':
      $bot->reply($chat, "You touched first inline button!");
      $bot->endCB($cbqID); //it's shorted 'callbackAnswer' function just for disable loading circle
      break;
    case 'Button2':
      $bot->reply($chat, "You touched second inline button!");
      $bot->endCB($cbqID);
      break;
    case 'Button3':
      $bot->reply($chat, "You touched third inline button!");
      $bot->endCB($cbqID);
      break;
    case 'cbTest1':
      $bot->callbackAnswer($cbqID, "This is test!");
      break;
    case 'cbTest2':
      $bot->callbackAnswer($cbqID, "This is test!", ['show_alert' => true]);
      break;
    case 'cbTest3':
      $bot->callbackAnswer($cbqID, "a.", ['url' => 'https://github.com/toxichead/telelibonphp']);
      break;
    default:
      exit('ok');
      break;
  }
}

exit('ok');
?>
```

## Sending usual keyboard and work with buttons ## 
```php
<?php
include 'tgLib.php';

const TOKEN = '995442052:AAHRIMxoAPt_pAc2XD_1rjU3LM8Tv3bVsKw'; //EXAMPLE OF TOKEN, IT DOES NOT WORKS
$bot = new tgBot(TOKEN);
$data = json_decode(file_get_contents('php://input'),true);
if (!$data) die('ok');
$text = $data['message']['text'];
$textArr = explode (' ', $text); //for finding commands and arguments f.e.
$chat = $data['message']['chat']['id'];
$id = $data['message']['from']['id'];
if ($text != null && isset($text))
  switch ($textArr[0]) //better than if-else conditions
  {
    case '/start':
      $bot->reply($chat, "*Hello!*\nI'm Telegram bot.");
      break;
    case '/openkeyboard':
      $rawButtons =
      [
        [
          "Button1",
          "Button2",
          "Button3"
        ],
        [
          'Hide this'
        ]
      ];
      $buttons = $bot->keyboardMakeup('keyboard', $rawButtons, ['resize_keyboard' => true, "one_time_keyboard" => false]); //array is not required, i just show examples of additional params
      $bot->reply($chat, "**Click the buttons!**", $buttons);
      break;
    case 'Button1':
    case 'Button2':
    case 'Button3':
      $bot->reply($chat, "You pressed the button!");
      break;
    case 'Hide':
      if ($textArr[1] == 'this' || $textArr[1] == 'keyboard')
        $bot->reply($chat, "Keyboard is hidden now.", $bot->hideKeyboard());
      break;
    default:
      exit('ok');
      break;
  }
exit('ok');
?>
```

## Kick, ban and tempban examples ##
```php
<?php
include 'tgLib.php';

const TOKEN = '995442052:AAHRIMxoAPt_pAc2XD_1rjU3LM8Tv3bVsKw'; //EXAMPLE OF TOKEN, IT DOES NOT WORKS
$bot = new tgBot(TOKEN);
$data = json_decode(file_get_contents('php://input'),true);
if (!$data) die('ok');

$text = $data['message']['text'];
$textArr = explode (' ', $text); //for finding commands and arguments f.e.
$chat = $data['message']['chat']['id'];
$id = $data['message']['from']['id'];
$first_name = $data['message']['from']['first_name'];
if ($data['message']['reply_to_message']['from']['id']) {$reply_author = $data['message']['reply_to_message']['from']['id'];}
if ($data['message']['reply_to_message']['message_id']) {$reply_message_id = $data['message']['reply_to_message']['message_id'];}
if ($text != null && isset($text))
  switch ($textArr[0]) //better than if-else conditions
  {
    case '/start':
      $bot->reply($chat, "*Hello!*\nI'm Telegram bot.");
      break;
    case '/kick':
      if ($reply_author){
        $bot->kick($chat,$reply_author);
        $bot->reply($chat,"[User](tg://user?id={$reply_author}) kicked, [{$first_name}](tg://user?id={$id}).");
      } else
          $bot->reply($chat, "Reply on message and write this command.");
      break;
    case '/tempban':
      if ($reply_author)
      {
        $unixtime = $bot->toUnix($textArr[1]); //ban period
        $bantime = time() + $unixtime; //date when person will be unbanned
        $tempban = $bot->tempban($chat,$reply_author,$unixtime);
        $bot->reply($chat,"[User](tg://user?id={$reply_author}) banned for a {$unixtime} seconds, [{$first_name}](tg://user?id={$id})."); //if $unixtime < 30 or $unixtime > 1 year - ban for forever
      } else
        $bot->reply($chat, "Reply on message with this command.");
      break;
    case '/ban':
      if ($reply_author)
      {
        $bot->tempban($chat,$reply_author,0); //if time is invalid, ban for forever
        $bot->reply($chat,"[User](tg://user?id={$reply_author}) banned forever, [{$first_name}](tg://user?id={$id})."); 
      } else
        $bot->reply($chat, "Reply on message with this command.");
      break;
    default:
      exit('ok');
      break;
  }

exit('ok');
?>
```