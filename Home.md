# Klíčové vlastnosti projektu
* Architektura aplikace je postavena na využití Redux Toolkit - error handling, udržení loggedIn stavu a api volání
* Snaha o redukci duplicitního kódu - obecné či styled komponenty, hooky a pomocné funkce

# Použité technologie
* Typescript
* Redux Toolkit - použití RTK včetně RTK Query pro udržení stavu aplikace a možnost přístupu k již získaným datům (z cache)
* Styled-Components - použito pro stylování všech React komponent, důraz na znovupoužitelnost
* React Markdown - knihovna, umožňující bezpečné renderování formátu markdown
* React Router

# Co nebylo implementováno
* Testování (obecně) - s testováním React projektů nemám zatím zkušenosti
* Axios - v rámci projektu mi postačilo využít Fetch a FetchBaseQuery wrapper z RTK, nicméně základní vlastnosti Axiosu znám a již jsem ho v minulosti použil
* Websockets - nestihl jsem jej implementovat, nicméně mám zkušenost se Socket.io v rámci své bakalářské práce (spojení bylo navázáno prostřednictvím  Redux action a vše probíhalo ve vlastním middleware)

# Co bylo částečně implementováno
* Responzivní design - vzhledem k času jsem pouze upravil media query pro skrytí Aside a odstranění margin left pro menší obrazovky (složka components/styledComponents/Container.tsx)
* U některých mutations v souboru slices/APISlice.tsx jsem nestihl provést cache update po jejich provedení
* Header a další komponenty je třeba dostylovat

# Co se nepovedlo
* Projekt jsem vytvářel ve svém školním depozitáři a nezavedl jsem v project issues a řídil jsem se svým checklistem - pojmenování commitů je špatné (např.: "design changes")
* Jelikož jsem použil knihovnu Formik, tak jsem nepřidal Markdown editor třetí strany - úspěšně jsem ho původně zakomponoval, ale z hlediska UX (při onChange eventu byl editor "zasekaný") jsem ho odstranil a ponechal pouze textarea