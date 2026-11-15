# Отделен потребител за Claude Code

Следващия слой изолация под който може да работи sandbox e като стартираме Claude Code през негов потребител, който е специално създаден за целта.

## Корекция на текущите права за достъп до нашата home папка

Спираме достъпа до нашата home папка с:
`chmod 700 /home/user`

Създаваме потребител **claude-code** с команда `useradd`:

`sudo useradd -m -s /bin/bash claude-code`

където:
 * **useradd** - по-ниско ниво на **adduser** и трябва за всичко да се дадат параметри
 * **-m** - създава home директория на потребителя
 * **-s /bin/bash** - задава login shell, като негова първа програма (в случая вместо /bin/sh, която няма история със стрелките и autocomplete)
 * **claude-code** - името на потребителя

Проверка дали има папка в home и с какви права с `ls -ld /home/*`
Поверка с `getent passwd claude-code` и очакван резултат **claude-code:x:1001:1002::/home/claude-code:/bin/bash**
Проверка дали членува в опасни групи с `id claude-code` и очкаван резултат **uid=1001(claude-code) gid=1002(claude-code) groups=1002(claude-code)**. uid и gid може и да не са тези, ако има и други потребители, но не трябва да има други групи, като **sudo**, **adm**, **docker** и др.

След това забраняваме логването с парола с:
`sudo passwd -l claude-code`

Проверка дали паролата му е заключена с `sudo passwd -S claude-code` и очакван резултат **claude-code L 2026-11-11 0 99999 7 -1**. L значи че не може да влзиза с парола, последна промяна/заключване на 2026-11-11, 0 може да сменя веднага, 99999 не изтича, предупреждава 7 дни преди изтичане (без значение в слчуая) и -1 е че акаунтът не се икзлючва след изтичане.

И логване по SSH, като в **/etc/ssh/sshd_config** добавим:
`DenyUsers claude-code` 

Проверка дали потребителя има sudo права с `sudo -l -U claude-code` и очакван резултат **User claude-code is not allowed to run sudo on ...**

## Инсталация на Claude Code

След това ни трябва инсталация на Claude Code. До момента има локална, която е само за основния потребител. Има вариант да има отделна за **claude-code**, но предпочитам глобална, за да се намали вероятността claude-code да модифицира сам собствената си инсталация или настройките. Инсталираме го в `/usr/local/bin`, като `root`:

`sudo install -o root -g root -m 755 /home/user/.local/share/claude/versions/2.1.323 /usr/local/bin/claude`

### Механизъм за обновяване

Създаваме скрипт за автоматично обновяване [update-claude-code.sh](https://github.com/atanasantonov/limiting-claude-code/blob/main/update-calude.sh). Скриптът е тестван и работи. След като е свален се мести в /usr папката и се стартира оттам.
```
f=/path-to-downloaded/update-calude.sh
bash -n "$f" && sudo install -o root -g root -m 755 "$f" /usr/local/sbin/update-claude && rm "$f"
```
Командите са:
`update-claude --check` - показва текуща версия и ъпдейт, ако има наличен (без sudo)
`sudo update-claude` - сваля последната версия
`sudo update-claude stable` - сваля от stable клона
`sudo update-claude 2.1.322` - сваля конкретна версия

Изключваме автоматичното обновяване в `managed-settings.json`, който е с по-висок приоритет от стандартния `settings.json`. Целта тук е да се изключи автоматичното обновяване, защото новия потребител няма да може да пише там и е възможно да се свали в home папката и да започне да работи оттам, което не искаме. Заедно с това прехвърляме други задължителни настройки, които не искаме да бъдат презаписани на ниво потребител:
```
sudo install -d -o root -g root -m 755 /etc/claude-code
echo '{
  "env": {
    "DISABLE_AUTOUPDATER": "1",
    "CLAUDE_CODE_DISABLE_MOUSE_CLICKS": "1"
  },
  "permissions": {
    "defaultMode": "default",
    "blockReadsOutsideWorkingDirectories": true,
    "blockWritesOutsideWorkingDirectories": true,
    deny": [
      "mcp__claude_ai_Gmail",
      "mcp__claude_ai_Google_Calendar",
      "mcp__claude_ai_Google_Drive",
      "mcp__claude_ai_Claude_Docs"
    ]
  },
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,    
    "allowUnsandboxedCommands": false,
    "excludedCommands": ["docker compose *"],
    "filesystem": {
      "allowManagedReadPathsOnly": true
    }
  },
  "tui": "fullscreen"
}' | sudo tee /etc/claude-code/managed-settings.json >/dev/null
sudo chmod 644 /etc/claude-code/managed-settings.json
```
Забраните за Google услугите може да се махнат, но аз му нямам доверие и не искам да има достъп нито до поща, нито до Drive. Иначе изолацията вече няма да е толкова изолация.

### Изтриване на локалната инсталация

Следва изтриване на локалната инсталация, ако има такава:
```
rm ~/.local/bin/claude && rm -r ~/.local/share/claude ~/.local/state/claude && rmdir ~/.claude/downloads && hash -r && which -a claude
```

### Проверка на инсталация през нашия потребител

Следва проверка - `claude doctor` трябва да покаже, че **claude** се стартира от `/usr/local/lib/claude-code/versions/*` (накъдето `/usr/local/bin/claude` е насочен към активната версия от скрипта **update-claude**) и че автоматичните ъпдейти са изключени. 

Вероятно ще има грешка че липсва файлът от който са стартира:
```
1 warning found                                                                                                                                                             
  - claude command at /home/user/.local/bin/claude missing or broken                                                                                                          
    Fix: Run claude install to repair the installation. 
```
Това е защото е имало локална инсталация и не пречи. Любезните предложения на Claude Code за инсталация и поправки ги пропускаме, за да не го инсталира пак локално.

### Стартиране на Claude Code с новия потребител

`sudo -iu claude-code claude`

На въпросите:
1. Тема по избор (Dark примерно).
2. Начин на вход: същият като този до момента
3. Линк: браузърът не се отваря сам. Копираме, логваме се, взимаме кода и го слагаме в терминала.
4. Доверяваме се на /home/claude-code.

Добавяме и още едно правило в /home/claude-code/settings.json:
```
"permissions": {
    "deny": [
      "mcp__claude-artifacts"
    ]
  }
```

## Даване на права за достъп на caude-code на папки за проекти

Даването и отнемането на права става чрез ACL (Access Control Lists) с командата [setfacl](https://www.geeksforgeeks.org/linux-unix/linux-setfacl-command-with-example/):

`setfacl -option file_owner:file_permission filename`

Опциите, които ползваме основно са:
**-m** - промяна или добавяне на ACL правило 
**-d** - задава правила по подразбиране, включително за новите файлове
**-X** - означава че дава право да влиза в папките и да изпълнява само файлове, които вече са изпълними. Обикновените файлове не стават изпълними.
**-P** означава да не следва символни връзки.

Собственик на файла:
**u** - Потребител
**g** - Група
**o** - Други

Права върху файла:
**r** - Четене
**w** - Писане
**x** - Изпълнение

### Права само за четене

`sudo setfacl -R -P -m u:claude-code:rX /home/user/path/read-only-folder`

### Права за писане

`sudo setfacl -R -P -m u:claude-code:rwX /home/user/path/read-write-folder`

### Права по подразбиране на всички папки, включително и за новите такива:

`sudo find /home/user/path/read-write-folder -type d -exec setfacl -d -m u:claude-code:rwX,u:user:rwX {} +`

### Забрана за достъп на папки и файлове (след даване на права!)

```
sudo setfacl -R -P -m u:claude-code:--- /home/user/path/read-only-folder/restricted-folder
sudo find /home/user/path/read-only-folder/restricted-folder -type d -exec setfacl -d -m u:claude-code:--- {} +
sudo setfacl -m u:claude-code:--- /home/user/path/read-only-folder/restricted-file.ext
```







