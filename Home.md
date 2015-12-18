# Creatures hunting - information system
## Project of PA165 Vývoj programových systémů v jazyce Java<br>
Autumn 2015.

**Task:** _After a nuclear disaster there are a lot of mutans, zombies and other creatures wandering through some areas of our world. A handful of survivals must defend themselves agains these creatures. There are available various kinds of weapons, each weapon has different useability against some monster. This system should enable storing information about monsters (name, height, weight, agility, ...), areas where the monsters live (name, description, area) and available weapons (name, gun-reach, ammunition used). Aministrator of the system should be able to perform CRUD operations on all entities. Ordinary user will use this system to record his experience which weapon could be efficiently used against the monster as well as to assign areas where the creature has been spotted._

**Specification of the information system:** 
* The system includes 4 (+1) entities: Creature, Area, Weapon, User (and WeaponEfficiency)

**About the information system**<br>
The system is divided into 4 modules:<br>
* Persistence layer<br>
* Service layer<br>
* Api layer<br>
* WebApp layer - _includes REST layer_<br>

The web of the system is divided into 5 parts.
1. Home - basic information about the system.
2. Creatures 
- Users may display list of all creatures, the highest and the heaviest creatures.
- More information about the creature is available after click on the chosen creature.
- Users see creature type, height, eight and description.
- Users see the most efficient weapons against the chosen creature and all creatures of the same type (may click on others creatures)
- Admin may delete the creature
3. 
4.
5.

The fifth module (InitialData), which occurs in the system, only initializes the data in the database. 

Developers:<br>
Martin Zbořil
[IS MUNI](https://is.muni.cz/auth/osoba/409973)
[LinkedIn](https://cz.linkedin.com/pub/martin-zbo%C5%99il/a7/693/4a8) <br>
Karel Vaculík
[IS MUNI](https://is.muni.cz/auth/osoba/357619)<br>
Pavel Veselý
[IS MUNI](https://is.muni.cz/auth/osoba/448290)<br>
Jakub Mičulka
[IS MUNI](https://is.muni.cz/auth/osoba/430626)<br>

## Third milestone:
* Implemented web application for Creatures hunting information system
* Implemented REST interface
* Implemented login into the system

## Second milestone:
* Implemented Service (and Facade) Layer
* The project split into three modules: Api,Service and Persistence layer

## First milestone:
### Use case diagrams:
* Whole system - roles Ordinary survival and Admin (and generalized Survival) <br>
![Use Case - Creatures hunting](https://github.com/Vaculik/creatures-hunting/blob/master/Diagrams/Creatures%20hunting%20UC.jpg?raw=true)
* Store information UC <br>
![Store information UC](https://github.com/Vaculik/creatures-hunting/blob/master/Diagrams/Store%20information%20UC.jpg?raw=true)
* Get information UC <br>
![Get information UC](https://github.com/Vaculik/creatures-hunting/blob/master/Diagrams/Get%20information%20UC.jpg?raw=true)

### Class diagram:
![Class diagram](https://github.com/Vaculik/creatures-hunting/blob/master/Diagrams/Creatures%20hunting%20CLASS.jpg?raw=true)

### Implemented requirements:
* 4 entities - Creature, Area, Weapon, User
* DAO layer and its implementation to each entity
* Unit tests to each entity

The instructions for running the system are in the README file. 