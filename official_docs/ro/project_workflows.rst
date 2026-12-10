Organizarea monitorizării pe teren
**********************************

Ghidul urmărește o campanie în care observatorii vizitează unități de
eșantionare denumite, în două runde. Fiecare unitate are o formă pe hartă,
iar observatorii trebuie să promoveze un test despre protocol înainte de
a prelua o sarcină. Stabiliți datele, observațiile și dovezile necesare
conform protocolului de teren folosit în proiect.

Cum lucrează modulele împreună
==============================

* **Managerul de geometrii** (``geometry_management``) păstrează formele
  reutilizabile, cum ar fi parcele, transecte sau puncte. Pagina de
  administrare arată cine are drept efectiv de încărcare cu fiecare formă.
* **Clasificarea** (``classification``) atribuie unităților de eșantionare
  identificatori stabili și le organizează ierarhic. Asociază unitățile cu
  una sau mai multe geometrii și furnizează opțiunile pentru unități și
  elementele părinte din formulare.
* **Modulul de monitorizare** (``survey_management``) creează din aceste unități
  sarcini pentru runde cu date stabilite. Gestionează înscrierile și
  repartizarea, acordă acces la formele aferente și asociază observațiile
  încărcate cu sarcinile trimise pentru evaluare.
* **Testele de cunoștințe** (``knowledge_test``) permit publicarea testelor
  și acordarea certificatelor. O campanie poate cere certificate pentru
  înscriere și repartizare.

O unitate de eșantionare este un concept din clasificare. Geometria asociată
arată unde se desfășoară activitatea. Sarcina leagă unitatea de o rundă și de
o versiune a șablonului de protocol. Unitatea selectată în formular, forma
afișată pe hartă și geometria înregistrată ca dovadă au roluri diferite.

1. Pregătirea proiectului
=========================

În :doc:`administrarea modulelor <modules>`, activați managerul de geometrii
și clasificarea înainte de a configura campania. Modulul de monitorizare
necesită clasificarea. Activați modulul de teste dacă doriți să verificați
pregătirea observatorilor în OpenBioMaps. Acordați acces la module
administratorilor, coordonatorilor și participanților vizați. Apartenența
la grupurile de participanți ale campaniei se verifică separat.

Instalați după caz interfețele pentru clasificare, monitorizare și teste
din managerul SPA, în versiunile potrivite modulelor. Porniți
:doc:`procesul de lucru în fundal <jobs>` actualizat înainte de a deschide
campania sau testele utilizatorilor. Administratorul proiectului creează
prima campanie și desemnează coordonatorii. Aceștia gestionează campania
din spațiul de lucru disponibil în profil.

2. Crearea și cartografierea unităților de eșantionare
======================================================

1. În administrarea clasificării, creați un vocabular ierarhic. De exemplu,
   adăugați situl **Pajiștea de nord** sub **Pajiști**, apoi parcelele
   **N-01** și **N-02** în acel sit. Puteți importa vocabularul din CSV.
   Verificați corespondența coloanelor și previzualizarea înainte de aplicare.
   Identificatorul UUID al conceptului se păstrează la redenumire.
2. Încărcați formele de eșantionare în managerul de geometrii. De exemplu,
   folosiți un fișier GeoJSON cu un poligon denumit pentru fiecare parcelă.
   În pagina de administrare, selectați formele și conceptele aferente și
   verificați previzualizarea asocierilor înainte de aplicare. Folosiți
   nume pe care observatorii le vor recunoaște pe hartă.
3. Verificați dacă fiecare concept de monitorizat are geometria asociată.
   Conceptele descendente nu moștenesc geometria conceptului părinte. Dacă
   unitatea are mai multe forme asociate, modulul le grupează ca țintă a
   sarcinii. Un șablon generic poate folosi o unitate fără geometrie.
   Verificarea distanței necesită o geometrie țintă.

Listele simple de etichete pot descrie caracteristici precum accesibilitatea
sau habitatul. Folosiți ierarhia pentru unitățile de eșantionare și listele
pentru atributele pe care doriți să le filtrați sau să le editați separat.

3. Pregătirea formularelor de încărcare
=======================================

1. Deschideți :doc:`gestionarea formularelor <upload_forms>`. Pregătiți
   formularul de observații pentru clienții care vor colecta date.
   Publicați un formular API pentru aplicația mobilă. Dacă observatorii
   vor trimite date și din browser, folosiți un formular web existent.
2. Adăugați un câmp de tip listă sau cu completare automată, cu sursa
   Clasificare, pentru unitatea de eșantionare. Configurați ierarhia și
   câmpurile părinte, dacă este cazul, cum ar fi situl și parcela. Indicați
   același câmp al unității în sursa de dovezi a șablonului. Poziția GPS
   sau geometria înregistrată pe hartă constituie dovada spațială și se
   configurează separat.
3. Verificați data observației și coloana de dată configurată în tabelul
   destinație. Configurați :doc:`listele de observații <observation_events>`
   și câmpurile pentru trasee sau atașamente cerute de protocol. Dacă
   protocolul înregistrează nedetectarea, definiți valoarea care trebuie
   introdusă. În lipsa unor observații corespunzătoare, verificarea
   semnalează lipsa dovezilor.
4. Salvați și publicați formularele asociate. Modulul de monitorizare
   folosește cea mai recentă versiune publicată din familia formularului.
   Păstrați formularul activ și tabelul său destinație în concordanță cu
   sursa de dovezi.

De exemplu, salvați UUID-ul conceptului parcelei în ``sampling_unit`` și
momentul observației în ``observed_at``. În șablon, selectați ``sampling_unit``
drept coloană a unității în sursă. În setările tabelului sursă, configurați
``observed_at`` drept coloană a datei observației. Folosiți numele reale ale
coloanelor proiectului.

4. Publicarea testului și definirea calificării
===============================================

1. În administrarea testelor, creați întrebări despre protocol. Puteți
   folosi text, imagini sau sunet. Alcătuiți testul din întrebări fixe sau
   extrase aleatoriu. Configurați grupurile vizate, pragul de promovare,
   disponibilitatea și regulile de feedback. Verificați previzualizarea,
   apoi publicați testul.
2. Creați un certificat activ, de exemplu **Calificare pentru monitorizarea
   pajiștilor**. Selectați testele necesare și perioada de valabilitate.
   Certificatul se acordă după promovarea tuturor testelor cerute.
3. Cereți unui observator să deschidă modulul de teste din profil și să
   susțină testul publicat. După promovare, acesta poate verifica rezultatul
   și starea certificatului în același spațiu. Ca administrator, verificați
   acordarea certificatului în pagina de rezultate.

5. Crearea campaniei și repartizarea sarcinilor
===============================================

1. Stabiliți începutul, sfârșitul și fusul orar al campaniei, ramurile de
   clasificare, grupurile de participanți și coordonatorii. Selectați
   certificatul necesar în setările campaniei. Creați rundele de
   **primăvară** și **vară** în perioada campaniei. Rundele aceleiași
   campanii nu se pot suprapune, nici la capetele intervalelor. Verificați
   datele înainte de a crea sarcini. Datele rundei devin fixe după crearea
   primei sarcini.
2. Creați un șablon de sarcină. Adăugați fiecare sursă de dovezi, câmpul
   unității de eșantionare și formularele publicate care scriu în sursă.
   Configurați sursele obligatorii și verificările, de exemplu durata minimă
   a listei, distanța față de parcelă sau o fotografie obligatorie. Folosiți
   pragurile stabilite de protocol. O versiune nouă a șablonului păstrează
   sarcinile anterioare asociate versiunii lor inițiale.
3. În ierarhie, selectați unitățile sau ramurile, runda și șablonul.
   Verificați previzualizarea și creați sarcinile. Fiecărui concept îi poate
   reveni o sarcină pe rundă. Sarcina păstrează geometria țintă de la creare
   pentru evaluare.
4. Repartizați sarcina unui observator eligibil sau deschideți înscrierile.
   Înscrierea individuală se face pentru fiecare sarcină. Un pachet cuprinde
   sarcinile deschise și nerepartizate dintr-o ramură pentru o singură rundă.
   Coordonatorul aprobă cererea sau repartizează direct un participant
   eligibil. Verificați selecția înaintea unei repartizări în grup.

Toate certificatele cerute trebuie să fie valabile la înscriere și la
repartizare. Participantul poate trimite o sarcină deja repartizată și
după expirarea sau revocarea unui certificat.

6. Sincronizarea și colectarea pe teren
=======================================

1. Ca observator, deschideți sarcina din profil și verificați unitatea, runda
   și formularele. Linkul către formularul web precompletează câmpul
   unității de eșantionare. În aplicația mobilă, selectați același proiect
   și cont, sincronizați proiectul și actualizați formularul asociat cât
   timp aveți acces la internet. Dacă este necesar, apăsați lung pe numele
   formularului pentru a-l actualiza.
2. Căutați formele repartizate în stratul parcelelor permanente de
   eșantionare de pe harta mobilă. Ele pot apărea și pe harta pentru
   introducerea poziției din formular. Activați stratul dacă este ascuns.
   Acesta arată unde se află unitatea. La înregistrarea observației,
   selectați unitatea în formular și introduceți poziția sau geometria
   cerută de protocol.
3. Într-un formular asociat, lista de clasificare pentru unitate și câmpurile
   părinte configurate oferă doar unitățile din sarcinile eligibile și
   elementele lor ascendente. Regula se aplică opțiunilor din formularele web
   și mobile. Lista poate fi goală până când primiți o sarcină. Dacă aveți
   mai multe sarcini, verificați detaliile pentru a alege unitatea corectă.
4. Înregistrați data observației în intervalul rundei, porniți și încheiați
   lista conform protocolului și colectați traseele sau fotografiile cerute.
   Încărcați înregistrările și atașamentele. Apoi deschideți sarcina și
   trimiteți-o spre evaluare cu rezultatul și explicația, după caz.
   Încărcarea datelor și trimiterea sarcinii sunt operațiuni separate.

Sarcina acordă acces la geometriile proiectului asociate la momentul
respectiv unității, cât timp repartizarea este eligibilă. Repartizarea către
alt participant sau închiderea retrage accesul acordat prin sarcină.
Accesul acordat manual sau prin alte sarcini poate păstra geometria
disponibilă. Sincronizați din nou proiectul pentru a actualiza harta.

Filtrarea opțiunilor se aplică doar formularelor asociate explicit unui șablon
de monitorizare. Permisiunile obișnuite pentru formulare și date se aplică
în continuare. În formularul web clasic, un câmp ``obm_geometry`` compatibil
poate oferi selectarea din listă dacă geometria este disponibilă la încărcare.

7. Evaluarea dovezilor și închiderea sarcinii
=============================================

Procesul de fundal caută observațiile după unitate, data observației în
intervalul rundei și observatorul căruia îi revine sarcina. Verifică apoi
condițiile șablonului pe baza metadatelor listelor și a traseelor sau
fișierelor asociate. Din spațiul de evaluare, consultați rezultatele și harta.
Ținta salvată în sarcină poate diferi de forma actuală dacă un administrator
a editat unitatea după crearea sarcinii.

Acceptați sarcina sau returnați-o cu o explicație. O vizită la o unitate
inaccesibilă poate fi trimisă cu o explicație și evaluată ca omisiune.
Documentați motivul când acceptați o abatere. Așteptați confirmarea deciziei
de către procesul de fundal. Folosiți harta și lista de acoperire pentru a
găsi unitățile fără sarcini sau sarcinile care mai trebuie evaluate.

Înainte de lansarea campaniei
=============================

Parcurgeți o sarcină cu un cont de participant. Verificați cerința de
certificare, repartizarea, stratul parcelelor permanente și opțiunile de
unitate din formular. Trimiteți o listă de observații și confirmați că
procesul de fundal o găsește la evaluarea sarcinii.

* **Forma lipsește de pe harta mobilă.** Verificați asocierea geometriei cu
  conceptul și accesul efectiv de încărcare al observatorului în managerul
  de geometrii. Actualizați proiectul pe dispozitiv și verificați stratul.
* **Formularul nu oferă unități.** Verificați dacă formularul publicat asociat
  este activ, scrie în destinația corectă, câmpul unității folosește
  Clasificarea și participantul are o sarcină eligibilă.
* **Sarcina nu are dovezi.** Verificați contul folosit la încărcare, unitatea,
  data observației, identificatorul listei și starea încărcării. După
  corectarea datelor sau a setărilor, cereți o reverificare din spațiul de lucru.
