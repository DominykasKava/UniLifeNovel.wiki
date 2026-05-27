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
Paleidus žaidimą atsidaro pagrindinis meniu, kuriame yra:
* Start
* Load
* Settings
* Quit

Paspaudus **"Start"** užkraunama pirma žaidimo scena ir pradedamas dialogas.  
Paspaudus **"Load"** atidaromas save slotų meniu, kuriame rodomi visi save failai ir galima grįžti prie išsaugotos žaidimo vietos.  
Paspaudus **"Settings"** atidaromas nustatymų langas, kuriame galima pakeisti teksto rašymo greitį.  
Paspaudus **"Quit"** žaidimas uždaromas.  

### Žaidimo eiga:
* Žaidimo metu dialogas tęsiamas spaudžiant klaviatūros tarpą arba pelės klavišą.  
* Kai kuriuose žaidimo vietose atsiranda mygtukai su pasirinkimais, kuriuos galima pasirinkti naudojant klaviatūros rodykles + enter arba pelės klavišą.  
* Dešiniajam viršutiniam kampe yra mygtukas **"Save"**, kurį paspaudus atsidaro save failų slotai ir galima pasirinkti į kurį save slotą išsaugoti.