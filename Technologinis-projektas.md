# **UniLife Novel**

**Komandos nariai**
* Dominykas Kavaliauskas
* Benediktas Tumas
* Miglė Pazniokaitė
* Mykolas Labunskas

## **Techninė užduotis**  
Sukurti vizualinės novelės tipo žaidimą, kuriame žaidėjas gali skaityti dialogus tarp veikėjų ir pats daryti įtaką istorijos eigai pagal tam tikrus pasirinkimus, kurie atveria skirtingas istorijos šakas ir pakeisti žaidimo pabaigą.

Pagrindinės žaidimo funkcijos:
* Dialogų rodymas 
* Veikėjų vardų ir portretų rodymas
* Pasirinkimų sistema
* Istorijos šakojimas
* Trust lygis pagal pasirinkimus
* Save/load sistema
* Pagrindinis meniu ir nustatymai

Naudojami įrankiai:  
* Unity + C#
* Visual studio
* GitHub Desktop

### **Sistemos architektūra**  
Žaidimas yra suskirstytas į atskiras sistemas, kurios yra atsakingos už skirtingas funkcijas.  

Dialogue Manager:
* Dialogų nuskaitymas iš failų
* Teksto atvaizdavimas ekrane
* Veikėjų vardų ir portretų valdymas

Choice Manager:  
* Pasirinkimų generavimas
* Istorijos šakojimas
* Sprendimų rezultatų valdymas
* Pasirinkimų įtaką istorijai

Save/Load Manager:
* Žaidimo progreso išsaugojimas
* Žaidimo progreso atkūrimas
* Save slots

UI Manager:
* Dialogo langai
* Pasirinkimų mygtukai
* Meniu ir nustatymų ekranai

## Naudotojo dokumentacija