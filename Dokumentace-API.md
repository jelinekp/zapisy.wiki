Hmm... takže vy chcete vyvíjet vlastní aplikaci, která odsud bude tahat data a zobrazovat je svým vlastním způsobem, jo? V tom případě jste na správném místě.

API Zápisů je rozdělené na dvě části: čtení a zápis.

## Stačí mi data načítat
V tom případě vás budou zajímat soubory [/workbooks.json](workbooks.json), [/workbooks-grouped.json](workbooks-grouped.json) (seznam zápisů), [/exams.json](exams.json) (seznam písemek), /subjects.json (seznam předmětů - užitečné při přidávání písemek) a /groups.json (seznam skupin). Do budoucna počítáme také s /homework.json (úkoly) a /plist.json (seznam lidí na zkoušení).

## Chci i přidávat
Pro zápis dat je nutné se přihlásit náhodným kódem, který Marek téměř každému členovi třídy velmi téměř náhodně vygeneroval. Tento kód budete v budoucnu používat jako jeden z parametrů pro .post HTTP requesty. Všechny akce budete volat na [/api/v1/](https://zapisy.markaos.cz/api/v1/). Veškeré informace o parametrech prozatím nalezenete v kódu na [/api/v1/db.php](https://github.com/jelinekp/zapisy/blob/master/api/v1/db.php).

Jak spravně volat parametry:

(TODO: Až Marek bude chtít, nebo až se Robert bude znovu nudit v biologii) 😛