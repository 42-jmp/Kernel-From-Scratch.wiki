# Kernel From Scratch — Documentation

## 1. Présentation du projet

Kernel From Scratch (KFS) est un projet du cursus de l'école 42 visant à développer progressivement un noyau de système d'exploitation à partir de zéro.

L'objectif est de comprendre comment un système d'exploitation interagit avec le matériel, gère ses ressources et fournit des abstractions aux programmes.

Notre kernel est développé en Rust et en assembleur pour une architecture x86 32 bits.

Contrairement à un programme classique, il fonctionne sans système d'exploitation sous-jacent, sans bibliothèque standard et sans environnement d'exécution préexistant.

Cette approche est appelée **bare metal**.

---

## 2. Sommaire

- [Choix technologiques](#3-choix-technologiques)
- [Architecture du projet](#4-architecture-du-projet)
- [Processus de démarrage](#5-processus-de-démarrage)
- [Composants du kernel](#6-composants-du-kernel)
- [Gestion des paniques](#7-gestion-des-paniques)
- [Compilation](#8-compilation)
- [Virtualisation](#9-virtualisation)
- [Avancement](#10-avancement)
- [Philosophie de développement](#11-philosophie-de-développement)

---

## 3. Choix technologiques

| Technologie | Rôle |
|---|---|
| Rust | Développement du kernel |
| Assembleur x86 | Initialisation du processeur |
| NASM | Assemblage du code ASM |
| GRUB | Chargement du kernel |
| Multiboot | Protocole de démarrage |
| GNU ld | Édition des liens |
| GNU Make | Automatisation de la compilation |
| QEMU | Environnement matériel virtuel |
| KVM | Accélération matérielle |
| TCG | Émulation logicielle de secours |

### Pourquoi Rust ?

Rust permet de développer des composants bas niveau tout en conservant des garanties de sécurité mémoire.

Notre approche consiste à utiliser les fonctionnalités sûres du langage lorsque cela est possible et à isoler les opérations nécessitant `unsafe` dans des modules spécialisés.

Nous utilisons notamment :

- **Ownership** : gestion de la propriété des données.
- **Borrowing** : contrôle des emprunts et des références.
- **Lifetimes** : vérification de la durée de vie des références.
- **Traits** : définition d'interfaces et d'abstractions.
- **RAII** : gestion automatique des ressources.
- **Types atomiques** : synchronisation des accès partagés.
- **Macros** : génération de code à la compilation.
- **Compilation conditionnelle** : adaptation du code au contexte de compilation.

Le kernel fonctionne sans garbage collector et sans allocation dynamique à ce stade.

---

## 4. Architecture du projet

### Organisation du code source

```text
src/
├── boot.asm
├── main.rs
├── io.rs
├── mem.rs
├── string.rs
├── sync.rs
└── vga.rs
```

### Responsabilités des modules

| Fichier | Responsabilité |
|---|---|
| `boot.asm` | Initialisation du processeur et démarrage |
| `main.rs` | Point d'entrée Rust et gestion des paniques |
| `io.rs` | Communication bas niveau avec le matériel |
| `mem.rs` | Primitives de manipulation mémoire |
| `string.rs` | Manipulation des chaînes de caractères |
| `sync.rs` | Synchronisation des ressources partagées |
| `vga.rs` | Gestion de l'affichage en mode texte |

Chaque module possède une responsabilité distincte afin de limiter le couplage entre les différentes parties du kernel.

### Dépendances entre les modules

```text
boot.asm
    │
    ▼
main.rs
    │
    ├── io.rs
    ├── mem.rs
    ├── string.rs
    ├── sync.rs
    └── vga.rs
         │
         ├── io.rs
         └── sync.rs
```

---

## 5. Processus de démarrage

### Vue générale

```text
Machine virtuelle
        │
        ▼
       GRUB
        │
        ▼
     Multiboot
        │
        ▼
     boot.asm
        │
        ├── Désactivation des interruptions
        ├── Initialisation de la pile
        └── Activation du support SSE
        │
        ▼
    kernel_main()
        │
        ├── Initialisation VGA
        ├── Affichage de "42"
        └── Mise en attente du processeur
```

### 5.1. Initialisation assembleur

**Fichier :** `src/boot.asm`

Le fichier `boot.asm` constitue le premier point d'entrée de notre kernel.

Il contient un en-tête Multiboot permettant au bootloader de reconnaître le kernel.

Il prépare ensuite l'environnement nécessaire à l'exécution du code Rust.

Les opérations réalisées sont :

- Déclaration de l'en-tête Multiboot.
- Désactivation des interruptions masquables.
- Réinitialisation du Direction Flag.
- Initialisation d'une pile de 16 Kio.
- Configuration des registres CR0 et CR4.
- Activation du support SSE.
- Appel de la fonction `kernel_main()`.

L'activation du support SSE est nécessaire pour les bibliothèques Rust précompilées utilisées dans notre environnement.

### 5.2. Environnement Rust

**Fichier :** `src/main.rs`

```rust
#![no_std]
#![no_main]
```

#### `#![no_std]`

Désactive l'utilisation automatique de la bibliothèque standard Rust.

Un programme classique utilise les services d'un système d'exploitation pour accéder aux fichiers, au réseau, aux threads ou encore à la mémoire dynamique.

Dans notre kernel, ces services n'existent pas encore.

Rust dispose de trois bibliothèques principales :

| Bibliothèque | Fonctionnalités |
|---|---|
| `core` | Types fondamentaux, traits, itérateurs, Option, Result |
| `alloc` | Allocation dynamique, Vec, String, Box |
| `std` | Services système, fichiers, réseau, threads |

Nous utilisons uniquement `core` pour le moment.

#### `#![no_main]`

Désactive le point d'entrée Rust conventionnel.

Nous définissons notre propre point d'entrée, appelé directement depuis l'assembleur.

### 5.3. Point d'entrée du kernel

```rust
#[unsafe(no_mangle)]
pub extern "C" fn kernel_main() -> ! {
    vga::init();
    kprintln!("42");

    io::halt_loop()
}
```

| Élément | Rôle |
|---|---|
| `#[unsafe(no_mangle)]` | Conserve le nom du symbole |
| `pub` | Rend la fonction publique |
| `extern "C"` | Utilise la convention d'appel C |
| `-> !` | Indique que la fonction ne retourne jamais |
| `vga::init()` | Initialise l'interface d'affichage |
| `kprintln!()` | Affiche du texte |
| `io::halt_loop()` | Place le processeur en attente |

L'attribut `no_mangle` permet à l'assembleur de retrouver le symbole `kernel_main` sans que son nom soit modifié par le compilateur Rust.

---

## 6. Composants du kernel

### 6.1. Entrées et sorties matérielles

**Fichier :** `src/io.rs`

L'architecture x86 possède un espace d'adressage dédié aux ports d'entrée et de sortie.

Ce module fournit une interface minimale permettant de communiquer avec certains périphériques.

| Fonction | Description |
|---|---|
| `outb()` | Écrit un octet sur un port matériel |
| `halt_loop()` | Place indéfiniment le processeur en attente |

La fonction `outb()` utilise directement l'instruction assembleur `out`.

Elle est notamment utilisée pour communiquer avec le contrôleur VGA et modifier la position du curseur matériel.

La fonction `halt_loop()` utilise l'instruction `hlt`, qui suspend l'exécution du processeur jusqu'à un événement matériel approprié.

Cela évite de consommer inutilement des ressources dans une boucle infinie active.

### 6.2. Primitives mémoire

**Fichier :** `src/mem.rs`

En l'absence de bibliothèque standard et de libc, certaines fonctions fondamentales doivent être fournies par notre kernel.

Le compilateur Rust et LLVM peuvent générer automatiquement des appels à ces fonctions.

| Fonction | Description |
|---|---|
| `memcpy()` | Copie une zone mémoire sans chevauchement |
| `memmove()` | Copie une zone mémoire en gérant les chevauchements |
| `memset()` | Remplit une zone mémoire avec une valeur |
| `memcmp()` | Compare deux zones mémoire |
| `bcmp()` | Vérifie si deux zones mémoire diffèrent |

Ces fonctions manipulent directement des pointeurs bruts.

Elles nécessitent l'utilisation de `unsafe`, car le compilateur ne peut pas garantir la validité des adresses manipulées.

Les accès volatils empêchent notamment LLVM de transformer certaines boucles en appels récursifs aux fonctions que nous sommes en train d'implémenter.

Ce module ne constitue pas encore un gestionnaire de mémoire ou un allocateur dynamique.

### 6.3. Manipulation des chaînes de caractères

**Fichier :** `src/string.rs`

Ce module fournit des fonctions utilitaires inspirées de la bibliothèque standard C.

| Fonction | Description |
|---|---|
| `strlen()` | Calcule la longueur d'une chaîne C |
| `strcmp()` | Compare deux chaînes C |
| `strncmp()` | Compare au maximum N octets |
| `strlen_bytes()` | Calcule la longueur utile d'une tranche d'octets |
| `strcmp_bytes()` | Compare deux tranches d'octets |

Deux interfaces coexistent.

#### Interface bas niveau

Elle utilise des pointeurs bruts et des chaînes terminées par un octet nul.

Ces opérations nécessitent `unsafe`.

#### Interface Rust sûre

Elle utilise des tranches d'octets (`&[u8]`) dont les limites sont connues.

L'objectif est de conserver la possibilité d'interagir avec des structures bas niveau tout en privilégiant les interfaces sûres dans le reste du kernel.

### 6.4. Synchronisation

**Fichier :** `src/sync.rs`

Certaines ressources du kernel sont partagées, notamment l'interface d'affichage.

Pour contrôler leur accès, nous avons implémenté notre propre mutex sous la forme d'un spinlock.

Contrairement à un mutex reposant sur un ordonnanceur, notre verrou utilise une attente active.

Lorsqu'une ressource est verrouillée, le processeur attend sa libération avant de poursuivre.

#### Composants

| Composant | Rôle |
|---|---|
| `AtomicBool` | Représente l'état du verrou |
| `UnsafeCell` | Permet la mutabilité intérieure |
| `Mutex<T>` | Protège une ressource |
| `MutexGuard<T>` | Représente un accès verrouillé |
| `Deref` | Permet l'accès en lecture |
| `DerefMut` | Permet l'accès en écriture |
| `Drop` | Libère automatiquement le verrou |
| `Ordering` | Contrôle l'ordre des opérations mémoire |

#### Fonctionnement

```text
Demande d'accès à une ressource
              │
              ▼
       Verrou disponible ?
         │           │
        Non         Oui
         │           │
         ▼           ▼
    Attente      Acquisition
     active       du verrou
         │           │
         └───►       ▼
               MutexGuard
                    │
                    ▼
             Utilisation
             de la ressource
                    │
                    ▼
                  Drop
                    │
                    ▼
            Libération du verrou
```

#### RAII

Le verrou est automatiquement libéré lorsque le `MutexGuard` sort de sa portée.

```rust
{
    let mut writer = WRITER.lock();

    writer.write_string("42");
}

// Le verrou est automatiquement libéré.
```

Ce mécanisme repose sur le principe du RAII :

**Resource Acquisition Is Initialization.**

La durée de vie du verrou est directement associée à celle de l'objet qui le représente.

Cette implémentation constitue une primitive minimale de synchronisation. Elle ne fournit pas encore de gestion spécifique des interruptions ou de l'ordonnancement.

### 6.5. Interface d'affichage VGA

**Fichier :** `src/vga.rs`

Le kernel utilise le mode texte VGA pour afficher des caractères sans bibliothèque graphique ni pilote fourni par un système d'exploitation.

#### Caractéristiques

| Propriété | Valeur |
|---|---|
| Largeur | 80 colonnes |
| Hauteur | 25 lignes |
| Nombre de cellules | 2 000 |
| Adresse mémoire | `0xB8000` |
| Taille d'une cellule | 2 octets |
| Taille du tampon visible | 4 000 octets |

Chaque cellule contient un caractère et un attribut de couleur.

```text
            16 bits / 2 octets

┌─────────────────┬─────────────────┐
│    Attribut     │    Caractère    │
│     8 bits      │     8 bits      │
├────────┬────────┼─────────────────┤
│  Fond  │ Texte  │   Code ASCII    │
│ 4 bits │ 4 bits │                 │
└────────┴────────┴─────────────────┘
```

Le bit supérieur de l'attribut peut servir au clignotement plutôt qu'à l'intensité du fond, selon la configuration VGA.

#### Structure d'une cellule

```rust
#[repr(C)]
struct ScreenChar {
    ascii: u8,
    color: ColorCode,
}
```

L'attribut `#[repr(C)]` garantit une disposition mémoire compatible avec la représentation attendue par le matériel.

#### Structure du Writer

```rust
pub struct Writer {
    row: usize,
    column: usize,
    color: ColorCode,
    buffer: *mut ScreenChar,
}
```

Le `Writer` conserve l'état courant de l'affichage :

- La ligne actuelle.
- La colonne actuelle.
- La couleur du texte et du fond.
- L'adresse du tampon VGA.

#### Fonctionnalités

- Affichage de caractères ASCII.
- Affichage de chaînes de caractères.
- Gestion des couleurs.
- Effacement de l'écran.
- Retours à la ligne.
- Tabulations.
- Effacement du caractère précédent.
- Défilement automatique.
- Positionnement du curseur matériel.
- Affichage formaté.

#### Accès volatils

Les accès au tampon VGA utilisent les fonctions :

```rust
ptr::write_volatile()
ptr::read_volatile()
```

Ces opérations indiquent au compilateur que les accès mémoire doivent être conservés.

Cela est nécessaire car cette zone mémoire est directement utilisée par le matériel.

#### Protection de l'affichage

```rust
pub static WRITER: Mutex<Writer> =
    Mutex::new(Writer::new());
```

La ressource globale `WRITER` est protégée par notre mutex.

Cela permet de contrôler les accès concurrents à l'interface d'affichage.

### 6.6. Affichage formaté

Rust fournit le trait `core::fmt::Write`, utilisable sans bibliothèque standard.

Notre pilote VGA implémente ce trait :

```rust
impl fmt::Write for Writer {
    fn write_str(&mut self, s: &str) -> fmt::Result {
        self.write_string(s);
        Ok(())
    }
}
```

Cette implémentation permet de réutiliser le système de formatage natif de Rust sans réimplémenter intégralement un `printf`.

#### Macros disponibles

```rust
kprint!("Hello");
kprintln!("42");
```

#### Formatage

```rust
let value = 42;

kprintln!("Value: {}", value);
kprintln!("Hexadecimal: {:#x}", value);
kprintln!("Binary: {:b}", value);
```

#### Fonctionnement interne

```text
kprintln!()
     │
     ▼
kprint!()
     │
     ▼
format_args!()
     │
     ▼
vga::_print()
     │
     ▼
WRITER.lock()
     │
     ▼
fmt::Write
     │
     ▼
Writer::write_string()
     │
     ▼
Tampon VGA
```

Ce système ne nécessite aucune allocation dynamique.

---

## 7. Gestion des paniques

Puisque nous utilisons `#![no_std]`, nous devons fournir notre propre gestionnaire de panique.

```rust
#[cfg(not(test))]
#[panic_handler]
fn panic(info: &PanicInfo) -> ! {
    unsafe { vga::WRITER.force_unlock() };

    vga::WRITER
        .lock()
        .set_color(vga::Color::White, vga::Color::Red);

    kprintln!("KERNEL PANIC: {}", info);

    io::halt_loop()
}
```

### Fonctionnement

Lorsqu'une panique Rust survient, notre gestionnaire :

1. Force la libération du verrou VGA.
2. Configure un texte blanc sur fond rouge.
3. Affiche les informations de la panique.
4. Arrête la progression du kernel.

### Pourquoi libérer le verrou ?

Une panique peut survenir pendant qu'une ressource est verrouillée.

Si le gestionnaire tente d'acquérir ce même verrou, il risque de rester bloqué indéfiniment.

La fonction `force_unlock()` permet de libérer le verrou sans attendre la destruction du `MutexGuard`.

Cette opération est `unsafe` et repose sur l'hypothèse que le détenteur précédent du verrou ne reprendra jamais son exécution et qu'aucun autre contexte n'utilise encore la ressource.

Le gestionnaire traite uniquement les paniques Rust. Il ne constitue pas encore un gestionnaire des exceptions matérielles du processeur.

---

## 8. Compilation

Le projet utilise GNU Make comme système de compilation principal.

Cargo est facultatif et peut être utilisé pour faciliter le développement avec rust-analyzer.

### Compilation 32 bits

Le compilateur Rust installé sur notre machine de développement dispose initialement uniquement des bibliothèques compilées pour l'architecture x86_64.

Notre kernel utilise la cible :

```text
i686-unknown-linux-gnu
```

Les bibliothèques Rust 32 bits sont récupérées depuis les dépôts Fedora accessibles sur les machines de 42.

Elles sont extraites localement dans `.toolchain/`, sans installation système et sans privilèges administrateur.

La cible Linux est utilisée comme base de compilation 32 bits. Le kernel ne doit cependant dépendre d'aucun service Linux.

### Pipeline de compilation

```text
 src/boot.asm              src/main.rs
      │                         │
      ▼                         ▼
     NASM                     rustc
      │                         │
      ▼                         ▼
   boot.o                  libkernel.a
      │                         │
      └────────────┬────────────┘
                   │
                   ▼
           GNU ld + linker.ld
                   │
                   ▼
                kfs.bin
                   │
                   ▼
              GRUB / xorriso
                   │
                   ▼
                kfs.iso
                   │
                   ▼
               QEMU / KVM
```

### Commandes

| Commande | Description |
|---|---|
| `make` | Compile le kernel et génère l'image ISO |
| `make check` | Vérifie les outils nécessaires |
| `make setup` | Prépare les bibliothèques Rust |
| `make run` | Lance le kernel |
| `make clean` | Supprime les fichiers compilés |
| `make fclean` | Supprime les fichiers compilés et la toolchain locale |
| `make re` | Recompile entièrement le kernel |
| `make help` | Affiche les commandes disponibles |

---

## 9. Virtualisation

### QEMU

QEMU fournit un environnement matériel virtuel dans lequel notre kernel peut être exécuté.

Il reproduit notamment :

- Un processeur.
- De la mémoire.
- Des périphériques.
- Une interface d'affichage.

Cela permet de tester notre kernel sans remplacer le système d'exploitation de la machine hôte.

### KVM

KVM signifie **Kernel-based Virtual Machine**.

Il s'agit d'une fonctionnalité du noyau Linux permettant d'utiliser les capacités de virtualisation matérielle du processeur.

Grâce à KVM, la plupart des instructions du kernel invité peuvent être exécutées directement par le processeur physique.

### TCG

TCG signifie **Tiny Code Generator**.

Il s'agit du moteur d'émulation logicielle de QEMU.

Lorsque KVM n'est pas disponible, TCG permet de continuer à exécuter le kernel sans accélération matérielle.

### Configuration retenue

```makefile
QEMUFLAGS := -machine accel=kvm:tcg -m 128M
```

Cette configuration permet :

- D'utiliser KVM en priorité.
- D'utiliser TCG si l'initialisation de KVM échoue.
- D'allouer 128 Mio de mémoire à la machine virtuelle.

### Différence entre QEMU et KVM

```text
             Notre kernel
                   │
                   ▼
                  QEMU
                   │
          ┌────────┴────────┐
          ▼                 ▼
         KVM               TCG
   Virtualisation       Émulation
     matérielle         logicielle
          │                 │
          └────────┬────────┘
                   ▼
          Processeur physique
```

QEMU et KVM sont complémentaires.

QEMU fournit l'environnement matériel virtuel, tandis que KVM accélère son exécution.

---

## 10. Avancement

### KFS_1 — Fonctionnalités implémentées

- [x] En-tête Multiboot
- [x] Point d'entrée assembleur
- [x] Initialisation de la pile
- [x] Configuration du support SSE
- [x] Point d'entrée Rust
- [x] Primitives mémoire
- [x] Manipulation des chaînes de caractères
- [x] Mutex de type spinlock
- [x] Interface d'affichage VGA
- [x] Affichage de `42` implémenté
- [x] Gestion des couleurs
- [x] Curseur matériel
- [x] Défilement de l'écran
- [x] Affichage formaté
- [x] Gestionnaire de panique

### Fonctionnalités restantes et évolutions futures

- [ ] Gestion du clavier
- [ ] Gestion de plusieurs écrans
- [ ] Gestion des interruptions
- [ ] Gestion des exceptions matérielles
- [ ] Gestion avancée de la mémoire
- [ ] Allocation dynamique

> Une fonctionnalité implémentée n'est pas nécessairement une fonctionnalité entièrement testée et validée.

---

## 11. Philosophie de développement

Notre objectif n'est pas uniquement d'obtenir un kernel fonctionnel, mais également de comprendre chaque mécanisme nécessaire à son fonctionnement.

Nous privilégions :

- Une architecture modulaire.
- Des responsabilités clairement séparées.
- Des interfaces simples.
- Une utilisation maîtrisée de `unsafe`.
- L'absence de dépendances inutiles.
- Une gestion explicite des ressources.
- Une documentation évoluant avec le code.
- Une compréhension des mécanismes matériels et logiciels.

Chaque composant sera progressivement détaillé dans sa propre page de documentation.

---

*Kernel From Scratch — 42 Paris*