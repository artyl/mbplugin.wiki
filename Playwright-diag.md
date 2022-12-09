Запустите питон из папки установленного mbplugin:

`папка_установки_mbplugin\python\python.exe`

Увидим примерно вот это:  
[[/image/playwright_diag1.png]]

В появившемся консольном окне выполните такую команду (лучше скопируйте и вставьте чтобы избежать опечаток):  

`import os;os.system('python -m pip install playwright')`  

Увидим примерно вот это:  
[[/image/playwright_diag2.png]]

Затем в том же окне вот это:

`import os;os.system('python -m playwright install chromium')`

Если хромиум уже был установлен то будет вот так:  
[[/image/playwright_diag3_1.png]]  
Если хромиум установился в процессе выполнения этой команды то будет вот так:  
[[/image/playwright_diag3_2.png]]

Потом вот это 

`import os;os.system('python -m playwright cr')`

В открывшемся браузере идем в chrome://version/ и в разделе **Командная строка** смотрим откуда у нас запущен chrome.exe если он запустится 
[[/image/playwright_diag4.png]]
Вывод команды сохраните для дальнейших разборок, на случай если все это не поможет.