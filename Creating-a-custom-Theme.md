# Creating a custom Theme

A custom Theme is created using HTML Code in a PHP file and a seperate CSS file. You can also add JavaScript Code. But first you should use the basic example Theme to start with.

## Rename the Example Theme

1. Copy `conf/themes/example/` to `conf/themes/<THEME-NAME>/` (Replace <THEME-NAME> with the name of your new Theme)
2. Rename `conf/themes/*<THEME-NAME>*/SiPacTheme_example.php` to `conf/themes/<THEME-NAME>/SiPacTheme_<THEME-NAME>.php` and open this file with an editor. 
3. In Here you have to change the line `class SiPacTheme_example extends SiPacTheme` to `class SiPacTheme_<THEME_NAME> extends SiPacTheme`

## Editing the Theme
You can now change the html code in the function `get_layout()`, add/change a JavaScript function in `get_js_functions()` or change the css code in the file `conf/themes/<THEME-NAME>/chat.css`. 
You can also uncomment optional functions to further customize the theme. For example you can use a custom time format by uncommenting and changing the function `get_post_date()`.

## Apply the Theme

Open the file, where the chat gets called (e.g. index.php) and add the line `$chat_settings['theme'] = "<THEME-NAME>";` before `$chat = new SiPac_Chat($chat_settings);`. You File should look like this


    ...

    $chat_settings['mysql_database'] = "example_database";
    $chat_settings['theme'] = "<THEME-NAME>";

    require_once dirname(__FILE__)."/src/php/SiPac.php";
    $chat = new SiPac_Chat($chat_settings);

    ...

## Commit the new Theme with git

If you are happy with your theme, you can publish it with git. Because the folder `conf` will be ignored, you have to copy your theme folder to `src/themes/<THEME-NAME>`