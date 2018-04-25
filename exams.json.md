Tento soubor obsahuje informace o písemkách. Verzi, kterou dostanete, ovlivníte parametrem `v` (`/exams.json?v=požadovaná_verze`). Pokud parametr neuvedete nebo požádáte o neznámou verzi, dostanete verzi 1 (proto je dobré kontrolovat, jaká verze byla načtena)

### Verze 1
    {
      "version": 1 (číslo),
      "exams": [
        {
          "subject": "lidsky čitelné pojmenování předmětu, např. Matematika" (řetězec),
          "range": "rozsah písemky" (řetězec),
          "date": "datum písemky ve formátu den.měsíc.rok bez přebývajících mezer" (řetězec),
          "notes": "poznámky k písemce" (řetězec),
          "author": "ID autora" (řetězec),
          "id": ID písemky, po dobu existence písemky se nezmění (číslo)
        }
        ...
      ]
    }

### Verze 2
Novinky: byl odstraněn výpis autora (v té době vždy 1) a poznámek, přibyly skupiny

    {
      "version": 2 (číslo),
      "exams": [
        {
          "subject": "lidsky čitelné pojmenování předmětu, např. Matematika" (řetězec),
          "range": "rozsah písemky" (řetězec),
          "date": "datum písemky ve formátu den.měsíc.rok bez přebývajících mezer" (řetězec),
          "group": "zkrácené jméno skupiny, např. ang1; VOLITELNÉ - pouze pokud je nastavena skupina" (řetězec),
          "id": ID písemky, po dobu existence písemky se nezmění (číslo)
        }
        ...
      ]
    }

### Verze 3
Novinky: ve výpisu mohou být i přiložené soubory

    {
      "version": 3 (číslo),
      "exams": [
        {
          "subject": "lidsky čitelné pojmenování předmětu, např. Matematika" (řetězec),
          "range": "rozsah písemky" (řetězec),
          "date": "datum písemky ve formátu den.měsíc.rok bez přebývajících mezer" (řetězec),
          "group": "zkrácené jméno skupiny, např. ang1; VOLITELNÉ - pouze pokud je nastavena skupina" (řetězec),
          "link": { VOLITELNÉ - pouze pokud jsou k písemce přiloženy soubory / odkazy
            "type": "typ odkazu, bylo určeno pro již neexistující podprojekt Zápisů" (řetězec),
            "data": "samotný odkaz, ve verzi 3 je bezpečné toto pole brát jako URL" (řetězec),
          },
          "id": ID písemky, po dobu existence písemky se nezmění (číslo)
        }
        ...
      ]
    }

### Verze 4
Novinky: znovu přidán autor, tentokrát jako lidsky čitelný text

    {
      "version": 4 (číslo),
      "exams": [
        {
          "subject": "lidsky čitelné pojmenování předmětu, např. Matematika" (řetězec),
          "range": "rozsah písemky" (řetězec),
          "date": "datum písemky ve formátu den.měsíc.rok bez přebývajících mezer" (řetězec),
          "group": "zkrácené jméno skupiny, např. ang1; VOLITELNÉ - pouze pokud je nastavena skupina" (řetězec),
          "link": { VOLITELNÉ - pouze pokud jsou k písemce přiloženy soubory / odkazy
            "type": "typ odkazu, bylo určeno pro již neexistující podprojekt Zápisů" (řetězec),
            "data": "samotný odkaz, ve verzi 3 je bezpečné toto pole brát jako URL" (řetězec),
          },
          "author": "lidsky čitelné jméno autora, např. Marek Černoch" (řetězec),
          "id": ID písemky, po dobu existence písemky se nezmění (číslo)
        }
        ...
      ]
    }