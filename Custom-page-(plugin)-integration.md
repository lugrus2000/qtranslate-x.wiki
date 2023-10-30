Руководство по интеграции опубликовано и поддерживается на веб-сайте [qTranslate-X](https://qtranslatexteam.wordpress.com/integration/).

Примечания, предоставленные пользователем:

Используйте перехватчик `i18n_admin_config` и возвращайте массив с данными вашей пользовательской формы.

Пример: идентификатор формы `my_form`, идентификатор поля `my_field` :

```php
add_filter('i18n_admin_config', 'any_name');
// она должна быть объявлена ​​как обычная функция
// объявление метода класса вызовет странную ошибку в загрузчике файлов
function any_name($admin_config) {
  $admin_config[] = array(
    'forms' => array(
      'my_form' => array(
        'fields' => array(
          'my_field' => array()
        ),
      ),
    ),
  );
  return $admin_config;
}
```

В массиве $admin_config есть и другие возможные ключи:

```php
  $admin_config[] = array(
    'preg_delimiter' => '#', // i have no idea
    'pages' => array(
       // это регулярное выражение, и имя страницы должно соответствовать вашей пользовательской странице.
      'page-name.php' => '^(?!.*page=[^=&]+).*$'
    ),
    'forms' => array(
      'my_form' => array(
        'fields' => array(
          'my_field' => array()
        ),
      ),
    ),
  );
```