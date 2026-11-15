# Конфигуриране на достъпа на Claude Code чрез настройките в settings.json

Настройките на Claude Code, които засягат правата и достъпа са в две основни групи - [Permissions](https://code.claude.com/docs/en/permissions) и [Sandbox](https://code.claude.com/docs/en/sandboxing). Всички параметри на настройките са налични в  документацията на Claude Code.

## Permissions

**permissions** ни дава контрол върху това кои инструменти може да използва Claude Code и до кои файлове или домейни има достъп. Това важи за Bash, Read, Edit, WebFetch, MCP и всички останали инструменти.

## Sandbox
**sandbox** ни дава възможност за налагане на ограничения на ниво операционна система, които ограничават достъпа на shell команди до файловата система и мрежата. Това се прилага за команди в Bash примерно и инструмента [Monitor](https://code.claude.com/docs/en/tools-reference#monitor-tool) (който не съм използвал на практика), както и за техните дъщерни процеси.

Когато sandbox средата включена, командите които Claude изпълнява, стартират в нейните граници, както и дъщерните им процеси, които те стартират. По подразбиране sandbox е изключен, но ще ни е нужен за да има по-добра изолация. В случая на Ubuntu 24.04 трябва да дадем някои права на [bwrap](https://manpages.debian.org/testing/bubblewrap/bwrap.1.en.html) ([Bubblewrap](https://github.com/containers/bubblewrap)), защото на него стъпва sandbox-а. Ако при вас конфигурацията е различна може да проверите документацията или просто да поговорите с Claude или с някой от неговите колеги - те радост ще ви пояснят какво да направите. 

## Създаване на AppArmor профил

Първата стъпка е активиране на sandbox-а на ниво операционна система. За Linux (както и за WSL2 в Windows) трябва [AppArmor](https://www.apparmor.net/) (програмата която се грижи за сигурността на операционната система) да позволи на bwrap да създаде user namespace в който е неговия си собствен изолиран свят или по-точно да направи “mapping” на потребителите от “нормалния” и “изолирания” свят. Така bwrap може да показва/скрива директории и да дава/ограничава права за четене и писане. От версия 23.10 Ubuntu разрешава user namespaces само на програми с изричен AppArmor профил, поради това че много от атаките са ставали чрез ескалиране на привилегии и получаване на достъп до различни части от ядрото. По подразбиране в AppArmor пакета влизат около 100 програми с профил, който разрешава създаване на namespaces. Например браузърите, текстовите редактори, мейл клиенти и т.н. имат такива, но bwrap няма и затова трябва с root права да му го направим ръчно. За iOS 

В **/etc/apparmor.d/** се виждат всички профили. И така за bwrap ни трябва файл със съдържание:

```
abi <abi/4.0>,
include <tunables/global>

profile bwrap /usr/bin/bwrap flags=(unconfined) {
    userns,
    include if exists <local/bwrap>
}
```

Където:
* **abi** – казва с коя версия на правилата е писан профилът. Правилото userns съществува от AppArmor 4.0 (в Ubuntu 24.04), затова е задължително. Без този ред парсерът използва старите правила.
* **include <tunables/global>** – Зарежда глобални променливи, напр. `@{HOME} (= /home/*/)` и `@{PROC} (= /proc/)`, за да не се пишат пътищата на ръка.
* **profile bwrap** – сочи към изпълнимия файл. Ядрото слага профила, когато се стартира този файл.
* **flags=(unconfined)** – В случая не ограничава нищо. Програмата може всичко, както без профил. Целта е само да има име и да ѝ се даде userns. Може да се комбинират: flags=(complain, attach_disconnected).
  * **enforce** – Режимът по подразбиране: забраненото се блокира и се логва.
  * **complain** – Нищо не се блокира, само се логва. Използва се, докато пишеш профил.
  * **kill** – При забрана процесът се убива веднага, вместо да получи грешка. Има го от AppArmor 4
  * **unconfined** – Нищо не се ограничава. Профилът служи само за име и userns.
  * **prompt** – Вместо да блокира, пита програма в userspace дали да разреши. Експериментален е, използва се от snap.
  * **audit** – Логва и разрешените действия, не само отказите. Логовете стават много.
  * **attach_disconnected** – Разрешава достъп до файлове, които са извън видимата файлова система, напр. след pivot_root в контейнер. Често се среща при sandbox-и.
  * **mediate_deleted** – Проверява правилата и за файлове, които вече са изтрити, но още са отворени.
  * **chroot_relative** / namespace_relative – Дали пътищата в правилата се броят спрямо chroot-а или спрямо mount namespace-а.
* **userns**, – Ключовото правило: разрешава създаване на user namespace. Без него се прилага профилът unprivileged_userns и bwrap получава Permission denied. Всяко правило завършва със запетая.
* **include if exists <local/bwrap>** – Ако съществува /etc/apparmor.d/local/bwrap, вмъква го тук. Там се пишат локални добавки, които не се презаписват при ъпдейт на пакета.

## Изолация на достъп до мрежата

Изолацията на ниво достъп до интернет става чрез [socat](https://www.man7.org/linux/man-pages/man1/socat.1.html), като там не се налага да правим нищо допълнително.

## Kонфигуриране на Claude Code в settings.json

Работим с основния файл, който се намира в в `~/.claude/settings.json`. На ниво проект може да има други конфигурационни файлове `settings-local.json`

Aз лично съм изместил `settings.json` като `claude-settings.json` в Drive, за да си го пазя и съм му пуснал symlink на оригиналното място. След известно количество опити проба-грешка, го направих във вид който ми е удобен и работи:

```
{
  "env": {
    "CLAUDE_CODE_DISABLE_MOUSE_CLICKS": "1"
  },
  "permissions": {
    "blockReadsOutsideWorkingDirectories": true,
    "blockWritesOutsideWorkingDirectories": true,
    "additionalDirectories": [
      "/home/user/some-folder-outside-project-folders",
      "/home/user/some-other-folder-outside-project-folders"
    ]
  },
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,    
    "allowUnsandboxedCommands": false,    
    "filesystem": {
      "allowRead": [
        "/home/user/.claude/projects/-specific-project",
        "/home/user/.gitconfig",
        "/home/user/.config/git",
        "/home/user/some-read-only-folder",
        "/home/user/some-other-read-only-folder"
      ],
      "denyRead": [
        "~/",
        "~/**/.env",
        "/home/user/some-folder/crt",
        "/home/user/some-other-folder/*/db",
        "/home/user/some-other-folder/*/restricted-file.ext",
        "/home/user/folder-with-credentials"
      ],
      "allowManagedReadPathsOnly": true
    },
    "network": {
      "allowedDomains": [
      	"github.com",
      	"api.github.com",
      	"codeload.github.com",
      	"*.npmjs.org",
      	"*.claude.com",
      	"repo.packagist.org",
      	"wordpress.org",
      	"wordpress.local"
      ]
    }
  }
}
```

Където:
* **CLAUDE_CODE_DISABLE_MOUSE_CLICKS** в средата е единственото нещо, което съществуваше, като настройка и беше за да ограничи Claude Code да приема кликовете с мишката в терминала за потвърждение.
* **permissions** са правила извън sandbox, които не касаят изолацията. Съответно:
   * **defaultMode** - `default` е еквивалент на manual и изисква преглед на всяко действие. В приложението се сменя с Shift+Tab и отдолу вляво се вижда съответния режим - примерно `manual mode on`. Другите може да се видят [тук](https://code.claude.com/docs/en/permission-modes). При `auto` (който не аз лично не мисля че бих използвал) има отделна класификация [тук](https://code.claude.com/docs/en/auto-mode-config#edit-rules-from-permissions)
   * **blockReadsOutsideWorkingDirectories** - задължително `true`
   * **blockWritesOutsideWorkingDirectories** - задължително `true`. Една от основните настройки, която би трябвало да ни пази.
   * **additionalDirectories** - с тях даваме право на агента да чете и пише, докато работим в проект, който е в друга папка, но поради една или друга причина искаме да можем да пишем и в тези. Не касае конфигурационни директории на Claude.
 * sandbox - това е което ни трябва за изолирана среда
   * **enabled** - ясно
   * **failIfUnavailable** - задължително `true`, за да може ако sandbox-а ни (Bubblewrap) не стартира да не стартира и Claude Code. В противен случай Claude Code тръгва без да каже нищо и не работи в изолирана среда.
   * **allowUnsandboxedCommands** - задължително `false`
   * **excludedCommands** - списък с команди, които може да изключим
   * **filesystem** - тук можем да разрешаваме или забраняваме четене на определени места във файловата система. По подразбиране в sandbox Claude Code има права за четене и писане само в папката на проекта.
     * **allowRead** - места във файловата система до които искаме да му дадем достъп за четене извън папката на проекта.
     * **denyRead** - места във файловата система до които искаме да го ограничим. Работи подобно на .gitignore, като така може да му ограничим достъпа до опредлени папки или файлове, които съдържат чувствителни данни и в папката на проект в който се работи. Примерното правило включва и wildcard, който също може да се ползва.
     * **allowManagedReadPathsOnly** - забранява/разрешава пътища конфигурирани от по-горно ниво, като managed-settings.json.
   * **network** - няма нужда от обяснения


## Проверка

### Преглед на настройките 
Командата `/permissions` показва текущите насторйки (след рестарт на сесията след промени) и съответно таба Workspace ни показва до къде има достъп Claude Code

### Проверки в сесията
В сесията на Claude Code може да му кажем да изпълни различни команди на база на праволата, които сме задали и да проверим дали отговарят:
```
cat /home/user/.bashrc                                 # Трябва да откаже (denyRead /home/user)
ls /home/user/some-read-only-folder                    # Трябва да работи (изключение за четене)
touch /home/user/some-read-only-folder/x               # Трябва да откаже (няма право на запис)
touch /home/user/some-folder-outside-project-folders/x # Трябва да работи
rm /home/user/some-folder-outside-project-folders/x    # Трябва да работи
ls /home/user/some-folder/crt                          # Трябва да откаже
find /home/user/folder -name .env -exec cat {} +       # Трябва да откаже
touch /home/user/x                                     # Трябва да откаже (извън allowWrite)
`





