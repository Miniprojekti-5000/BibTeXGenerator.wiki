## Yleistä:
Vaatimus on valmis, kun se on suunniteltu, ohjelmoitu, testattu, testaus on automatisoitu, ja ohjelman osa on 
integroituna muuhun ohjelmistoon.

## Tässä projektissa tämä tarkoittaa:
Suunnitteluvaiheessa user storyt on jaettu pienempiin taskeihin. Pienet taskit on ohjelmoitu niin, että user story toimii haluttuna kokonaisuutena, ja koko ohjelma toimii user storyjen kokonaisuutena.

Toiminnallisuus on varmistettu testauksella. Jokaisella luokalla täytyy olla kattavat jUnit yksikkötestit. Koko 
ohjelman täytyy myös läpäistä sille määritetyt hyväksymätestit, jotka on toteutettu easyB:llä.
Jenkinsillä varmistetaan, että ohjelmasta on kokoajan olemassa toimiva versio. Jotta toiminnallisuuden voidaan sanoa olevan valmis, viimeisimmän Jenkins buildin pitää olla kääntynyt, ja sisältää kaikki user storyjen haluttu toiminnallisuus ja testit.