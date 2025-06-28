# Offensive-Core
**Данное Wiki написано начиная только с версии v2.0!**

**Offensive-Core** - это большой проект сочетающий в себе многофункциональный игровой режим и сопутствующие к нему файлы написанные на языке Pawn для серверов в SA-MP. На основе реализованных методов можно создавать абсолютно любимые режимы и подрежимы для них. Код можно с лёгкостью модернизировать и расширять для своих нужд. В проекте представлены режимы: TDM, DM и Room.

Проект не является какой-либо модификацией других игровых режимов. Написан и продуман полностью с нуля.

Примечание:
- Команда на сервере для выдачи себе админки - **/admintest**
- Команда на сервере для настроек режимов - **/modes**

# Архитектура
В начале весь код был в одном файле с расширением .pwn, но в процессе работы стало ясно, что без разделения на модули дальнейшее развитие проекта будет затруднено.

В коде были реализованы различные режимы, сложные системы и другие функции, поэтому было принято решение разделить код на отдельные модули. Это было непросто, но выполнимо.

Ниже представлена структура проекта с указанием папок и файлов. Она кажется наиболее удобной и легко расширяемой.

## Папки

![](https://github.com/NikitaFoxze/Offensive-Core/blob/main/media/Wiki/Folder%20architecture%20in%20Offensive-Core.png)
- sources - корневая директория проекта.
- core - основная папка с базовыми модулями (админка, античит, БД и т.д.).
- modes - содержит поддиректории с игровыми режимами (DM, TDM и др.).
- modules - дополнительные модули (дина, промокоды, торговая площадка).

На данный момент это все основные папки с системами.

## Файлы

![](https://github.com/NikitaFoxze/Offensive-Core/blob/main/media/Wiki/File%20architecture%20in%20Offensive-Core.png)
- name_head.inc - файл содержащий основные макросы, функции т.д.
- name_td.inc - файл содержащий все TextDraw's системы.
- name_main.pwn - файл содержащий весь функционал системы.

Сейчас это основные файлы во всех системах, если хотите немного изменить архитектуру, то можете легко создавать новые файлы, к примеру
name_dialogs.inc - будет хранить все диалоги и естественно не забывайте подключать их.

# Ядро
- [database](https://github.com/NikitaFoxze/Offensive-Core/wiki/Режимы)
- [configs](https://github.com/NikitaFoxze/Offensive-Core/wiki/Режимы)
- [admin](https://github.com/NikitaFoxze/Offensive-Core/wiki/Режимы)
- [player](https://github.com/NikitaFoxze/Offensive-Core/wiki/Режимы)
- [core.pwn](https://github.com/NikitaFoxze/Offensive-Core/wiki/Режимы)

# Режимы
- [TDM](https://github.com/NikitaFoxze/Offensive-Core/wiki/Режим-TDM)
- [DM](https://github.com/NikitaFoxze/Offensive-Core/wiki/Режим-TDM)
- [Room](https://github.com/NikitaFoxze/Offensive-Core/wiki/Режим-TDM)
- [modes.pwn](https://github.com/NikitaFoxze/Offensive-Core/wiki/Режимы)

# Модули
- [dina](https://github.com/NikitaFoxze/Offensive-Core/wiki/Режимы)