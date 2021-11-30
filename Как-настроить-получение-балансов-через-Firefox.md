Все сложные настройки производятся через модуль для работы в режиме standalone (так что подробности ищите в разделе [Самостоятельно работающая версия](https://github.com/artyl/mbplugin/blob/master/standalone.md)), Этот режим нормально работает и при работе через mobilebalance с небольшими нюансами
1. Запустите `mbplugin\standalone\mbp.bat` - он все настроит и скопирует себя в папку в которой находится папка mbplugin, все дальнейшие шаги запускаем из папки в которой находится папка mbplugin  
2. Запускаем `mbp install-chromium firefox`  
3. Если Вы хотите использовать firefox для всех проверок через браузер (к сожалению не все сайты опсосов хорошо работают с firefox), то пропишите в файле `mbplugin.ini` в секции `[Options]` параметр
`browsertype = firefox`
4. Если вы хотите использовать firefox только для отдельных телефонов, то можно прописать `browsertype = firefox` в файле `phone.ini` в секции для конкретного телефона 

### ВАЖНОЕ ЗАМЕЧАНИЕ ДЛЯ ТЕХ КТО ТАКЖЕ ИСПОЛЬЗУЕТ MobileBalance
опции придется сохранять не в `phone.ini` а в `phones_add.ini`:  
Т.к. mobilebalance при работе удаляет все не свои опции из `phone.ini`, для такого случая предусмотрен файл `phones_add.ini` который нужно создать в той же папке что и `phones.ini`  
Параметры прописанные в нем при работе mbplugin перекрывают/дополняют то что прописано в `phones.ini`  
например если вы для телефона, который прописан у Вас в phones.ini в секции `[Phone] #2` хотите использовать firefox, то в файле phones_add.ini вы создаете секцию   
`[Phone] #2`  
с параметром   
`browsertype = firefox`  
Подробнее про `phones_add.ini` см в разделе [Совместное использование standalone версии и MobileBalance](https://github.com/artyl/mbplugin/blob/master/standalone.md#совместное-использование-standalone-версии-и-mobilebalance-хранение-паролей)