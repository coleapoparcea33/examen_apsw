## Eroarea 1
- Pași de reproducere și date folosite: Deschid pagina principală și apăs „Ghid” în meniu.
- Rezultat observat: Apare „Pagină inexistentă”.
- Rezultat așteptat: Se deschide ghidul la /ghid.
- Fișier, componentă și cauză: src/App.jsx, App. Linkul ducea la /ajutor, dar ruta este /ghid.
- Modificare efectuată: Am schimbat to="/ajutor" în to="/ghid".
- Retestare și rezultat: Apăs „Ghid” și se deschide corect.

## Eroarea 2

- Pași de reproducere și date folosite: Scriu „permis”, aleg categoria Transport și apăs „Resetează”.
- Rezultat observat: Textul se golește, dar categoria Transport rămâne selectată.
- Rezultat așteptat: Catalogul revine la starea inițială, cu toate cele 6 servicii.
- Fișier, componentă și cauză: src/Catalog.jsx, Catalog. Funcția reset nu reseta categoria.
- Modificare efectuată: Am adăugat setCategory('') în funcția reset.
- Retestare și rezultat: După resetare ambele filtre sunt goale și apar 6 rezultate.
## Eroarea 3

- Pași de reproducere și date folosite
- Rezultat observat
- Rezultat așteptat
- Fișier, componentă și cauză
- Modificare efectuată
- Retestare și rezultat

## Servicii favorite
- Componente create sau modificate
- Unde se păstrează starea și cum se actualizează
- Teste efectuate și rezultate
