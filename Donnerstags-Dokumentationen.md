# Protokoll Jour Fixe

## Treffen 05.05.2022
<details>
<summary> Protokoll </summary>

[05_05_2022_Dokumentation_PG649.odt](https://github.com/Thomas-cr/PG649-3D-RPG/files/8638488/05_05_2022_Dokumentation_PG649.odt)

</details>


## Treffen 12.05.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Kay
* - [x] Leonard
* - [x] Markus
* - [x] Mathieu
* - [x] Thomas
* - [x] Tom
#### Creature Animator
* - [x] Carsten
* - [x] Jan
* - [x] Jannik
* - [x] Niklas
* - [x] Nils


### Besprechung von den letzten Themen
#### Vorgehen der Creature Generator Gruppe:
* Aufteilung in zwei Gruppen: Skelett -> Skin, Skin -> Skelett
    * Ziel: Herausfinden, welcher Ansatz besser ist
* Verwendung des Marching Cubes Algorithmus und der Metaballs Funktionen

#### Vorgehen der Creature Animation Gruppe:
* Bleibt bei Unity, da Unreal und Godot keine Alternativen sind
* Orientierung an den Scripten des ML-Agents Walker
    * Scripte dynamischer machen

#### Diversität der Creatures:
* Keine Einschränkung der Fortbewegung -> Creatures dürfen z.B. auch mit den Händen laufen
* Für Creature Generator: Orientierung des Aufbaus an ML-Agents Walker, Unity Tags verwenden

#### Aufbau des Git Repos:
* Modulares Vorgehen
* finale Spiel: importiert die einzelnen Features über den Unity Packet Manager als Packages
* -> Für jedes "Feature" ein seperates Reposetory anlegen


## Aufgaben bis nächste Woche
### Kurzfristig
#### Bis nächste Woche:
##### Creature Animation:
* kleine ML-Agents Projekte fertig stellen
* ML-Agents installieren und einrichten (wenn noch nicht geschehen)
* Reusable Skills Paper lesen
##### Creature Generator:
* Paper zu Automatic Rigging and Creature Animation lesen
* Untergruppen treffen sich spontan

## Nächstes Jour Fixe am 19.5.2022:
* Gemeinsam eine Timeline erstellen

</details>


## Treffen 19.05.2022
<details>
<summary> Protokoll </summary>

### Anwesenheit:
#### Creature Generator
* - [x] Jona
* - [x] Kay
* - [x] Leonard
* - [x] Markus
* - [x] Mathieu
* - [x] Thomas
* - [x] Tom
#### Creature Animator
* - [ ] Carsten (krank)
* - [x] Jan
* - [x] Jannik
* - [x] Niklas
* - [x] Nils


### Organisatorisches

* Jour Fixe nur noch online
    * Gleicher Termin
* Unity Version: 2021.3.3f1 (LTS)
* GitHub Branches löschen sobald Pull-Request abgeschlossen

### Besprechung von den letzten Themen
#### Creature Generator Gruppe:

* Aktuelle Aufgaben in GitHub als Issues dokumentiert

#### Creature Animation Gruppe:
* Keine "Reusable Skills" (nach dem Paper)
    * Aber: Low-level skills, z.B. laufen, springen, fliegen, angreifen...
* Wie soll das Spiel aussehen?
    * Perspektive: Ausprobieren und besten Ansatz wählen
* Wunsch an Generation:
    * Einschränkungen für Joints mitliefern
    * Typen von Joints z.B. als Tags mitliefern


## Aufgaben
#### Bis zum nächsten Treffen:
##### Creature Animation:

* Beispiel-Environments für low-level skills erstellen

##### Creature Generator:

* Wunsch von Animation:
    * Protoyp-Skelett bis nächste Woche
* Aktuelle Issues in GitHub bis zum nächsten Treffen erledigen

### Nächstes Jour Fixe am 02.06.2022

</details>


## Treffen 26.05.2022

Feiertag, daher ausgefallen