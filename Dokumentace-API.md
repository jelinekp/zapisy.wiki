Hmm... takže vy chcete vyvíjet vlastní aplikaci, která odsud bude tahat data a zobrazovat je svým vlastním způsobem, jo? V tom případě jste na správném místě.

API Zápisů je rozdělené na dvě části: čtení a zápis.

## Stačí mi data načítat
V tom případě vás budou zajímat soubory [/workbooks.json](workbooks.json), [/workbooks-grouped.json](workbooks-grouped.json) (seznam zápisů), [/exams.json](exams.json) (seznam písemek), /subjects.json (seznam předmětů - užitečné při přidávání písemek) a /groups.json (seznam skupin). Do budoucna počítáme také s /homework.json (úkoly) a /plist.json (seznam lidí na zkoušení).

## Chci i přidávat
Pro zápis dat je nutné se přihlásit (TODO: informace o přihlašování), dále stačí volat /api/v1 (TODO: dokumentace...)