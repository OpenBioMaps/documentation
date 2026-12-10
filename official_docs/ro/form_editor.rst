Editorul de formulare
*********************

Activați modulul de proiect ``form_editor`` și acordați acces atât utilizatorilor,
cât și administratorilor săi. În setări, alegeți formularele API publicate care
vor fi disponibile. Din pagina de încărcare, folosiți linkul de deschidere în
editor de lângă unul dintre aceste formulare sau deschideți editorul din
profil. Aici puteți trimite formulare și consulta înregistrările trimise.

Administratorii pot configura formulare asociate, inclusiv cu o limită de un
singur rând asociat. Dacă administratorul a configurat filtrele, înregistrările
pot fi filtrate după rânduri asociate și elemente JSON. Filtrul pentru liste
oferă o selecție de valori cu căutare. Filtrul pentru elemente JSON permite mai
multe comparații numerice pe același element. Câmpurile JSON necesită
actualizarea Supervisor ``project_forms_data.json_schema`` și o versiune Project
API care le acceptă.

Pentru salvarea ciornelor, aplicați actualizarea Supervisor **form_drafts
table** pentru proiect și folosiți o versiune Project API cu suport
pentru ciorne.
