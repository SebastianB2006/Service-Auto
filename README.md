# Service Auto – aplicație consolă (POO, C# / .NET)

Proiect pentru cursul de **Programare Orientată pe Obiecte**.
Aplicația simulează activitatea unui service auto: clienți, vehicule, mecanici, stoc de piese și ordine de lucru (reparații, revizii, diagnoze), cu salvarea și încărcarea stării din fișier.

## Echipa

| Membru | GitHub | Zonă de responsabilitate |
|---|---|---|
| Banca Sebastian-Florin | Elena3009(https://github.com/Elena3009) | Clienți, vehicule, persistență (fișiere) |
| Ardean Elena-Teodora | SebastianB2006(https://github.com/SebastianB2006) | Piese, servicii, ordine de lucru, consolă, Host |

## Funcționalități

- **Clienți:** adăugare, listare, căutare, ștergere
- **Vehicule:** asociate unui client (autoturism, utilitară, motocicletă)
- **Mecanici:** gestionare și alocare pe ordine de lucru
- **Stoc piese:** adăugare piese, verificare stoc, alertă pentru stoc scăzut
- **Ordine de lucru:** creare, adăugare servicii (revizie, reparație, diagnoză) și piese folosite, schimbare status, calcul cost total
- **Rapoarte (LINQ):** venit total, ordine per mecanic, istoric pe vehicul, piese cu stoc scăzut
- **Persistență:** salvare / încărcare stare în fișier JSON, cu tratarea erorilor de acces la fișier

## Model OO

### Diagrama modelului de domeniu

```mermaid
classDiagram
    direction TB

    class Persoana {
        <<abstract>>
        +int Id
        +string Nume
        +string Telefon
        +NumeComplet() string
    }
    class Client {
        +string Email
        -List~Vehicul~ _vehicule
        +Vehicule IReadOnlyList~Vehicul~
        +AdaugaVehicul(Vehicul vehicul)
        +StergeVehicul(string nrInmatriculare)
    }
    class Mecanic {
        +string Specializare
    }

    class Vehicul {
        <<abstract>>
        +string NumarInmatriculare
        +string Marca
        +string Model
        +int AnFabricatie
        +CoeficientManopera() decimal
    }
    class Autoturism {
        +int NumarUsi
        +CoeficientManopera() decimal
    }
    class Utilitara {
        +double CapacitateIncarcare
        +CoeficientManopera() decimal
    }
    class Motocicleta {
        +int CapacitateCilindrica
        +CoeficientManopera() decimal
    }

    class ServiciuAuto {
        <<abstract>>
        +string Descriere
        +CalculeazaCost(Vehicul vehicul) decimal
    }
    class Revizie {
        +decimal TarifFix
        +CalculeazaCost(Vehicul vehicul) decimal
    }
    class Reparatie {
        +string Defectiune
        +double OreManopera
        +decimal TarifOra
        +CalculeazaCost(Vehicul vehicul) decimal
    }
    class Diagnoza {
        +decimal TarifFix
        +CalculeazaCost(Vehicul vehicul) decimal
    }

    class Piesa {
        +string Cod
        +string Denumire
        +decimal Pret
        +int Stoc
        +ScadeStoc(int cantitate)
        +AdaugaStoc(int cantitate)
    }
    class PiesaFolosita {
        +int Cantitate
        +Valoare() decimal
    }

    class OrdinLucru {
        +int Id
        +DateTime DataPrimire
        +DateTime? DataFinalizare
        +StatusComanda Status
        +AdaugaServiciu(ServiciuAuto serviciu)
        +AdaugaPiesa(Piesa piesa, int cantitate)
        +CalculeazaTotal() decimal
        +Finalizeaza()
    }
    class StatusComanda {
        <<enumeration>>
        Deschisa
        InLucru
        Finalizata
        Anulata
    }

    Persoana <|-- Client
    Persoana <|-- Mecanic
    Vehicul <|-- Autoturism
    Vehicul <|-- Utilitara
    Vehicul <|-- Motocicleta
    ServiciuAuto <|-- Revizie
    ServiciuAuto <|-- Reparatie
    ServiciuAuto <|-- Diagnoza

    Client "1" o-- "*" Vehicul : deține
    OrdinLucru "1" *-- "*" ServiciuAuto : conține
    OrdinLucru "1" *-- "*" PiesaFolosita : conține
    PiesaFolosita "*" --> "1" Piesa : referă
    OrdinLucru "*" --> "1" Client
    OrdinLucru "*" --> "1" Vehicul
    OrdinLucru "*" --> "1" Mecanic : alocat
    OrdinLucru --> StatusComanda
```

### Diagrama arhitecturii (wrappers, persistență, dependențe)

Funcționalitatea este izolată de dependențele externe (consolă, fișiere) prin clase învelitoare, injectate prin interfețe.

```mermaid
classDiagram
    direction LR

    class Program {
        +Main(string[] args)
    }
    class MeniuConsola {
        -IConsoleWrapper _console
        +Ruleaza()
    }

    class IConsoleWrapper {
        <<interface>>
        +WriteLine(string text)
        +ReadLine() string
        +Clear()
    }
    class ConsoleWrapper

    class ClientService
    class InventarService
    class OrdinLucruService
    class RaportService

    class ServiceState {
        +List~Client~ Clienti
        +List~Mecanic~ Mecanici
        +List~Piesa~ Piese
        +List~OrdinLucru~ Ordine
    }

    class IStateRepository {
        <<interface>>
        +Save(ServiceState state)
        +Load() ServiceState
    }
    class JsonStateRepository

    class IFileWrapper {
        <<interface>>
        +Exists(string path) bool
        +ReadAllText(string path) string
        +WriteAllText(string path, string content)
    }
    class FileWrapper

    Program ..> MeniuConsola : creează prin Host / DI
    MeniuConsola ..> IConsoleWrapper
    MeniuConsola ..> ClientService
    MeniuConsola ..> InventarService
    MeniuConsola ..> OrdinLucruService
    MeniuConsola ..> RaportService

    ClientService ..> ServiceState
    InventarService ..> ServiceState
    OrdinLucruService ..> ServiceState
    RaportService ..> ServiceState

    Program ..> IStateRepository : încarcă / salvează
    IConsoleWrapper <|.. ConsoleWrapper
    IStateRepository <|.. JsonStateRepository
    JsonStateRepository ..> IFileWrapper
    IFileWrapper <|.. FileWrapper
```

## Principii POO aplicate

| Principiu | Unde se vede în proiect |
|---|---|
| **Încapsulare** | Câmpuri private + proprietăți cu validare (ex. `Piesa.Stoc` se modifică doar prin `ScadeStoc` / `AdaugaStoc`; lista de vehicule a clientului e expusă doar ca `IReadOnlyList`) |
| **Moștenire** | `Persoana` → `Client`, `Mecanic`; `Vehicul` → `Autoturism`, `Utilitara`, `Motocicleta`; `ServiciuAuto` → `Revizie`, `Reparatie`, `Diagnoza` |
| **Polimorfism** | `ServiciuAuto.CalculeazaCost(Vehicul)` și `Vehicul.CoeficientManopera()` sunt suprascrise în clasele derivate; `OrdinLucru.CalculeazaTotal()` lucrează cu orice tip de serviciu |
| **Compoziție** | `OrdinLucru` conține servicii și piese folosite (nu au sens fără el); `Client` agregă vehicule |
| **Abstractizare / DI** | `IConsoleWrapper`, `IFileWrapper`, `IStateRepository` – clasele de logică nu depind direct de `Console` sau `File` |

## Structura proiectului

```
service-auto/
├── ServiceAuto.sln
├── README.md
├── src/
│   └── ServiceAuto/
│       ├── Program.cs                 # GenericHost + înregistrarea dependențelor
│       ├── Models/                    # Persoana, Client, Mecanic, Vehicul..., Piesa, OrdinLucru
│       ├── Services/                  # ClientService, InventarService, OrdinLucruService, RaportService
│       ├── Persistence/               # IFileWrapper, FileWrapper, IStateRepository, JsonStateRepository
│       ├── UI/                        # IConsoleWrapper, ConsoleWrapper, MeniuConsola
│       └── Exceptions/                # StocInsuficientException, PersistenceException etc.
└── tests/
    └── ServiceAuto.Tests/             # teste unitare (xUnit)
```

**Convenții:** denumirile din domeniu sunt în română (`Client`, `OrdinLucru`), iar cele de infrastructură în engleză (`FileWrapper`, `IStateRepository`).

## Împărțirea sarcinilor

### Banca Sebastian-Florin – Clienți, vehicule, persistență
- [ ] Clasele `Persoana`, `Client`, `Mecanic`
- [ ] Ierarhia `Vehicul` (`Autoturism`, `Utilitara`, `Motocicleta`)
- [ ] `ClientService` (CRUD clienți și vehicule)
- [ ] `IFileWrapper` + `FileWrapper` cu tratarea erorilor (fișier lipsă, acces interzis, JSON corupt)
- [ ] `ServiceState`, `IStateRepository`, `JsonStateRepository`
- [ ] Teste unitare pentru modelele și serviciile proprii

### Ardean Elena-Teodora – Piese, servicii, ordine de lucru, consolă, Host
- [ ] `Piesa`, `PiesaFolosita`, `InventarService`
- [ ] Ierarhia `ServiciuAuto` (`Revizie`, `Reparatie`, `Diagnoza`)
- [ ] `OrdinLucru`, `StatusComanda`, `OrdinLucruService`
- [ ] `IConsoleWrapper`, `ConsoleWrapper`, `MeniuConsola`
- [ ] Configurare **.NET GenericHost** (`Program.cs`) și **ILogger**
- [ ] Teste unitare pentru modelele și serviciile proprii

### Împreună
- [ ] `RaportService` (expresii LINQ)
- [ ] Revizuirea reciprocă a pull request-urilor
- [ ] Prezentarea PPT: evoluția design-ului + deciziile principale
- [ ] README final

## Workflow Git

- Branch-ul `main` este protejat de lucru direct: fiecare funcționalitate se face pe un branch separat (`feature/modele-clienti`, `feature/ordine-lucru`, `feature/persistenta` etc.).
- Se integrează prin **Pull Request**, revizuit de celălalt membru.
- Commit-uri mici și dese, cu mesaje clare (ex. `Adaugă clasa Vehicul și subclasele`, `Tratează FileNotFoundException în FileWrapper`).
- Fiecare membru face commit-uri din propriul cont, la momente diferite, doar în zona proprie de responsabilitate.

## Evoluția design-ului (iterații)

| Iterație | Conținut | Observații |
|---|---|---|
| 1 | Model de bază: `Client`, `Vehicul`, `Piesa`, `OrdinLucru` | [de completat] |
| 2 | Ierarhii (`Vehicul`, `ServiciuAuto`), polimorfism la calculul costului | [de completat] |
| 3 | Wrappers pentru consolă și fișier, persistență JSON, tratarea erorilor | [de completat] |
| 4 | GenericHost, ILogger, LINQ, teste unitare | [de completat] |

> Se actualizează pe parcurs; de aici se construiesc slide-urile despre evoluția modelului.

## Decizii principale

- **Wrappers pentru consolă și fișier** – logica de business nu apelează direct `Console` / `File`, deci poate fi testată fără I/O real.
- **JSON (`System.Text.Json`) pentru persistență** – format lizibil, cu suport pentru serializare polimorfică (`[JsonDerivedType]`) pentru ierarhiile de clase.
- **Compoziție pentru `OrdinLucru`** – serviciile și piesele folosite fac parte din ordin și nu există independent de el.
- **Excepții proprii** (ex. `StocInsuficientException`) – erorile de domeniu sunt separate de cele tehnice.
- **Stare centralizată în `ServiceState`** – un singur obiect se salvează și se încarcă, iar serviciile operează pe el.
- **Injecția dependențelor prin GenericHost** – configurarea și durata de viață a serviciilor sunt gestionate într-un singur loc (`Program.cs`).

## Cerințe îndeplinite

- [ ] Model OO al contextului
- [ ] Încapsulare, moștenire, polimorfism, compoziție
- [ ] Salvare / încărcare din fișier, cu tratarea erorilor
- [ ] Clase învelitoare pentru consolă și fișier
- [ ] Colaborare pe GitHub (commit-uri ale ambilor membri)
- [ ] Slide-uri: evoluția design-ului și deciziile principale
- [ ] .NET GenericHost
- [ ] ILogger
- [ ] Bonus: LINQ
- [ ] Bonus: teste unitare

## Rulare

```bash
git clone https://github.com/<username>/service-auto.git
cd service-auto
dotnet build
dotnet run --project src/ServiceAuto
dotnet test
```

Cerințe: **.NET SDK 8** sau mai nou.
