# Relevés en lecture sur le parc RHEL 9 — procédure

Écrite le 2026-11-26 ; révisée le 2026-11-27 (libellés et liens de la table de
correspondance, titre de K7, commandes de rapport Q1 et Q2). **Éprouvée le
2026-11-26 sur la seule VM d'essai AlmaLinux 9.9 sans abonnement (Journal L57),
jamais jouée sur RHEL 9 ni sur le parc** au 2026-11-26.

**Documents non publiés** : le « fichier des faits » et le « Journal » cités
dans cette procédure, et les identifiants `Dnn`, `Onn` et `Lnn` qui y
renvoient, désignent des documents non publiés dans ce dépôt. `@VERIF` marque
un point non établi, suivi de l'endroit où le confirmer.

**Objet** : relever, sur une machine du parc et sur le poste de contrôle, les
faits dont dépend `update.yml` et qui n'ont pas pu être lus pendant l'écriture
du playbook, faute d'accès au parc (D7) : points ouverts O3, O4 et suivants du
fichier des faits. Les sorties rapportées sont consignées dans les documents
non publiés, avec l'étiquette `[PROPRIÉTAIRE-JOUÉ]`.

**Qui la joue** : le propriétaire, à la main, dans un shell de la machine du parc,
ou dans un shell du poste de contrôle pour C1, C2, C4, C5, K9 et K10.

**Ce qu'elle n'est pas** : ni un script, ni un playbook. Des commandes, une à une,
chacune lue avant d'être lancée.

## Classes

Reprises du Journal L57, où elles ont été mesurées **sur la VM d'essai** par des
témoins : relevé, sous `/etc /boot /var /tmp /home /root`, des dates de changement
d'état, de modification et des tailles des fichiers, et compte des lignes de
journal attribuées à `sudo`, avant et après chaque commande ou lot de commandes,
comparés au bruit d'un témoin seul.

- **A** — rien de mesurable **par ces témoins**. Cela **ne veut pas dire
  « n'écrit rien »** : les témoins ne voient ni les dates d'accès, ni `/usr`, ni
  `/run`, ni la mémoire, ni le réseau, ni un fichier créé puis supprimé autrement
  que par la modification de son répertoire, ni une écriture dans les fichiers de
  journalisation où le témoin écrit lui-même (`/var/log/messages`,
  `/var/log/secure`, `/var/log/audit/audit.log`, `/var/lib/rsyslog`).
- **B** — écriture mesurée par ces témoins, bornée et décrite ci-dessous.
- **C** — non établi.

Toutes les classes sont **sur la VM d'essai** ; aucune ne vaut pour RHEL 9.

## Consignes au propriétaire

1. **Jouer sur une seule machine d'abord**, rapporter, puis décider de la suite
   (autres machines, variantes de noyau, machines épinglées).
2. **Ne rien rediriger vers un fichier sur la machine cible.** Copier la sortie
   depuis l'écran.
3. **Masquer avant de rapporter**, en remplaçant par un repère :
   - nom d'hôte → `<hôte>` ; domaine → `<domaine>` ;
   - adresses IP ou MAC → `<adresse>` ;
   - noms de comptes → `<compte>` ;
   - identifiants d'abonnement, d'organisation et de système → `<identifiant>` ;
   - URL internes de dépôts → `<url-interne>` ;
   - nom de l'employeur → `<employeur>`.
   L'invite du shell porte souvent le nom d'hôte et le compte : ne pas la
   recopier.
4. **Désigner chaque machine par un alias neutre** (« machine A », « machine B »).
5. **Pour chaque commande, rapporter** : la commande telle que jouée ; son code de
   retour ; sa sortie ; la date et l'heure, lus par les commandes de rapport Q1
   et Q2 (ci-dessous).
6. **S'arrêter et rapporter**, sans aller plus loin, si une commande demande une
   confirmation, un mot de passe inattendu, ou annonce une installation ou une
   mise à jour.

## Numérotation et forme des commandes

La numérotation est celle du Journal L57 : P01 à P24, K1 à K10, C1, C2, C4, C5.
**Les trous sont voulus** : il n'existe pas de C3, et K4, K5 n'ont jamais été
joués. Q1 et Q2, commandes de rapport, sont propres à ce document et hors des
séries de L57 (où R1 et R2 désignent d'autres commandes).

Écarts avec L57, voulus :
- **pas de préfixe `ssh`** : L57 lisait la VM par SSH, le propriétaire joue dans
  un shell de la machine ;
- **`sudo` sans `-n`** : L57 a joué `sudo -n` sur une VM où `sudo` ne demande pas
  de mot de passe. Le mécanisme d'élévation du parc n'est pas connu (O4), et la
  journalisation de `sudo` sur le parc n'est pas mesurée ;
- **`<machine>` et `<inventaire>`** dans C4 et C5, à la place de la cible et de
  l'inventaire de l'essai.

Chemin du greffon `needs-restarting` :
`/usr/lib/python3.9/site-packages/dnf-plugins/` est le chemin **relevé sur la
VM d'essai**. Sur le parc, il se confirme par P12 avant de jouer P13 et P14.

## Commandes de rapport

| N° | Commande | Quand |
|---|---|---|
| Q1 | `echo $?` | **immédiatement après** chaque commande de la procédure, avant toute autre : elle affiche son code de retour |
| Q2 | `date --iso-8601=seconds` | une fois au début, une fois à la fin |

**Jamais éprouvées par témoin** : aucune classe ne leur est attribuée.
`date --iso-8601=seconds` a été jouée sur le poste de développement ; au cours de
L57, jamais dans la VM d'essai (elle l'a été dans la VM en L51, sans témoin).
`echo $?` suppose un shell qui tient le code de retour de la dernière commande
dans `$?`. @VERIF : shell du compte sur le parc.

## Groupe 1 — lectures de classe A sur la VM d'essai

Sur la machine du parc, sans élévation. **Classe A pour le lot P01 à P24** : un
seul témoin pour les vingt-quatre, aucune attribution à une commande prise seule.
K8 a eu son propre témoin. Sur la VM, aucune n'a écrit de façon mesurable.

| N° | Commande | Renseigne | Réserve pour RHEL 9 |
|---|---|---|---|
| P01 | `cat /etc/os-release` | identité de la distribution, sans Ansible (garde « Red Hat 9 ») ; O4 | ne donne pas les valeurs calculées par Ansible (C4, C5) |
| P02 | `uname -r` | noyau en cours ; O4, O20, règles de lecture de D3 | — |
| P03 | `rpm -q kernel kernel-core kernel-rt kernel-rt-core kernel-debug kernel-debug-core` | paquets noyau et variantes ; O5, O20, O32 | sur la VM, rc 4 avec quatre noms absents ; ne pas lire le code de retour comme un échec |
| P04 | `rpm -q --whatprovides kernel` | paquets qui fournissent « kernel » ; O5, O32 | — |
| P05 | `rpm -q --last kernel` | ordre d'installation des noyaux, avec P06 (comparaison que fait l'outil entre `installtime` et l'heure de démarrage) | ordre d'installation, pas ordre `rpm` |
| P06 | `uptime -s` | heure du dernier démarrage, avec P05 (même comparaison) | — |
| P07 | `ls /boot` | fichiers de noyau présents ; O20, O32 | des fichiers `*rescue*` peuvent exister sur le parc (aucun sur la VM) ; leur nom peut porter un identifiant à masquer |
| P08 | `cat /etc/sysconfig/kernel` | `UPDATEDEFAULT`, `DEFAULTKERNEL` ; O4, O9, O24, O27 | — |
| P09 | `cat /etc/dnf/dnf.conf` | `best`, exclusions, `installonly_limit` ; O4, O11 | peut contenir un proxy, des identifiants, des URL internes : à masquer |
| P10 | `ls /etc/dnf/plugins` | greffons configurés ; O43 | — |
| P11 | `rpm -q python3-dnf-plugins-core dnf-plugins-core yum-utils dnf-utils grubby python3-dnf` | paquets du greffon, de `grubby`, de `python3-dnf` ; D10, D13, O18, O19, O4 | rc non nul si des noms manquent (rc 2 sur la VM, deux absents) |
| P12 | `rpm -ql python3-dnf-plugins-core` | chemin du greffon sur la machine ; O18 | sortie longue |
| P13 | `grep NEED_REBOOT /usr/lib/python3.9/site-packages/dnf-plugins/needs_restarting.py` | liste des paquets surveillés par l'outil ; O41 | **tronquée** : ne rend que la première ligne d'une liste écrite sur plusieurs lignes (Journal L57, P13). Voir ci-dessous |
| P14 | `grep -F Reboot /usr/lib/python3.9/site-packages/dnf-plugins/needs_restarting.py` | les deux phrases que lit `update.yml` (règles de lecture de D3) | chemin à confirmer par P12 |
| P15 | `ls -la /etc/dnf/plugins/needs-restarting.d` | paquets surveillés en plus ; O18 | absent sur la VM (rc 2) |
| P16 | `ls -l /usr/bin/dnf` | cible du lien `dnf` ; O4 | — |
| P17 | `python3 --version` | version de Python ; O4 | — |
| P18 | `cat /etc/locale.conf` | langue du système ; O14, O19 | — |
| P19 | `locale -a` | locales installées ; O14 | — |
| P20 | `rpm -q dnf-automatic PackageKit` | mises à jour automatiques concurrentes ; O4 | — |
| P21 | `ls /etc/systemd/system/timers.target.wants` | minuteurs activés (mises à jour concurrentes) ; O4 | des noms de minuteurs peuvent révéler un outil interne : à masquer |
| P22 | `ls /etc/yum.repos.d` | fichiers de dépôts ; O4 (dépôts), en partie | des noms de fichiers peuvent révéler un miroir interne ou l'employeur : à masquer |
| P23 | `ls -la /etc/ansible/facts.d` | condition préalable de C4 et C5 | — |
| P24 | `rpm -q subscription-manager` | présence de l'outil d'abonnement ; O4 (`rhsm`), O43 | absent sur la VM |
| K8 | `systemd-analyze` | durée de démarrage affichée ; O4 | la sortie se cite, ce n'est pas une mesure de performance établie |

**P13, proposition non décidée (O41)** : lire le fichier du greffon en
entier, `cat /usr/lib/python3.9/site-packages/dnf-plugins/needs_restarting.py`.
**Jamais jouée, non éprouvée par témoin** ; même forme que les lectures P01, P08,
P09 et P18. Ce document ne lui attribue aucune classe.

## Groupe 2 — écriture mesurée, bornée (classe B sur la VM d'essai)

Le propriétaire décide s'il les joue.

| N° | Commande | Renseigne | Ce qu'elle a écrit sur la VM d'essai | Réserve pour RHEL 9 |
|---|---|---|---|---|
| K1 | `sudo grubby --default-kernel` | noyau par défaut, lu comme le lit `update.yml` (règles de lecture de D3) ; O4, O20 | 3 lignes de journal attribuées à `sudo` au-delà du bruit ; `/tmp` modifié sans fichier restant (déduit : un fichier créé puis supprimé, par `sudo` ou par `grubby`, O45). `grubenv` et `grub.cfg` n'apparaissent pas | **sous élévation**. Sans élévation, la VM a rendu rc 0 et une sortie fausse (`/boot`, Journal L36, V9) : ne pas la jouer sans `sudo` |
| K2 | `dnf needs-restarting -r` | réponse de l'outil de D3 et ses phrases ; O18 | fichiers d'un cache propre au compte sous `/var/tmp/dnf-<compte>-<suffixe>/` : `dnf.log`, `dnf.librepo.log`, `dnf.rpm.log`, `expired_repos.json`, `hawkey.log`, un verrou | sans élévation. Sur RHEL 9, effet des greffons d'abonnement non éprouvé : **classe C sur RHEL 9** (O43) |
| K3 | `dnf -q repoquery --installed --latest-limit=1 --qf %{version}-%{release}.%{arch} kernel` | noyau installé le plus haut, désigné comme le désigne `update.yml` (D12) ; O32 | même cache, mêmes fichiers que K2 | idem : **classe C sur RHEL 9** (O43) |
| K6 | `dnf repolist` | dépôts activés ; O4 | même cache : `dnf.log`, `dnf.librepo.log`, `dnf.rpm.log`, `expired_repos.json` | idem : **classe C sur RHEL 9** (O43). Les noms de dépôts peuvent révéler un miroir interne : à masquer |
| C4 | `ansible <machine> -i <inventaire> -m ansible.builtin.setup -a filter=ansible_os_family` | valeur que compare la garde « Red Hat 9 » ; O4 | sur la cible : `~/.ansible/tmp` du compte de connexion et `/tmp` modifiés sans fichier restant ; `/var/log/lastlog` et `/var/log/wtmp` modifiés (O44). Non départagé de C5 | joué depuis le poste de contrôle ; **condition préalable P23** ; la sortie porte le nom de la machine : à masquer ; écritures sur le poste de contrôle non établies (O47) |
| C5 | `ansible <machine> -i <inventaire> -m ansible.builtin.setup -a filter=ansible_distribution_major_version` | valeur **et type** que compare la garde « Red Hat 9 » (une chaîne `"9"` sur la VM) ; O4 | comme C4 | comme C4 |

**Condition préalable de C4 et C5** : P23 rend `/etc/ansible/facts.d` absent
(comme sur la VM d'essai, rc 2) ou vide. Raison : la documentation installée
d'`ansible-core` 2.20.7 (`ansible-doc ansible.builtin.setup`, option `fact_path`,
lue le 2026-11-26) dit que les fichiers exécutables de ce répertoire
sont exécutés par `setup`. Cette lecture n'est consignée ni au journal ni au
fichier des faits. @VERIF : relire `ansible-doc ansible.builtin.setup`, option
`fact_path`, et la consigner. Si le répertoire n'est pas vide, ne pas jouer C4 ni
C5, et rapporter sa liste.

## Groupe 3 — non établi (classe C)

| N° | Commande | Renseigne | Pourquoi C |
|---|---|---|---|
| K4 | `rpm -qa name='kernel*'` | tous les paquets noyau, variantes comprises ; O5, O20, O32 | **jamais jouée**. Le motif entre guillemets est écrit pour un shell de la machine ; il n'a pas été passé par `ssh`, qui le ferait relire par le shell distant |
| K5 | `subscription-manager status` | état `rhsm` ; O4, O43 | **jamais jouée** : la VM d'essai n'a pas d'abonnement ; contact du service et écritures inconnus ; la sortie peut porter des identifiants à masquer |
| K2, K3, K6 | voir le groupe 2 | voir le groupe 2 | **sur RHEL 9** : greffons d'abonnement non éprouvés (O43) |
| K9 | `ansible --version` (poste de contrôle) | version d'`ansible-core` et fichier de configuration ; O3 | écritures sur le poste de contrôle non établies (O47) ; la sortie porte des chemins personnels : à masquer |
| K10 | `ansible-config dump --only-changed` (poste de contrôle) | réglages d'Ansible changés ; aucun point ouvert ne le demande | écritures sur le poste non établies (O47) ; la sortie peut porter des variables d'environnement du compte : à masquer |

## K7 — `sudo -l`, hors des trois groupes

**K7, `sudo -l`** — renseigne le mécanisme d'élévation (O4). Jouée sur la VM
d'essai (`sudo -n -l`), **classe A** par les témoins : aucune ligne `sudo` au-delà
du bruit (O46). **Sortie porteuse d'un nom d'hôte et d'un nom de compte** ;
proposition non décidée : ne pas la jouer (O42).

## Poste de contrôle — C1 et C2, sans classe établie

Jouées sur le poste de développement, tenant lieu de poste de contrôle (Journal
L57). Les témoins de L57 ne portent que sur la VM d'essai, que C1 et C2 ne
touchent pas : **aucune classe n'est établie** pour elles sur le poste, ce qui
revient à C (O47).

| N° | Commande | Renseigne |
|---|---|---|
| C1 | `rpm -q ansible-core` | version d'`ansible-core` si elle vient d'un paquet `rpm` ; O3 |
| C2 | `python3 --version` | version de Python du poste de contrôle ; aucun point ouvert ne le demande |

## Ce que la procédure ne couvre pas

- les dates d'accès, le réseau, et tout ce que les témoins ne voient pas
  (§ Classes) ;
- RHEL 9 lui-même : aucune commande n'y a été jouée ;
- l'abonnement et ses greffons `dnf` (O43) ;
- l'élévation avec mot de passe : sur la VM d'essai, `sudo` n'en demande pas ;
- la concurrence d'un minuteur `dnf` : `dnf-makecache.timer` était actif sur la VM
  d'essai et n'a pas été neutralisé pendant L57 ;
- tout ce qui demande une écriture : installation, mise à jour, redémarrage,
  `grubby --set-default`, `UPDATEDEFAULT=no`.

## Correspondance commande → point ouvert ou décision

Points et décisions du fichier des faits.

| Point ou décision | Commandes |
|---|---|
| O3 — version d'`ansible-core` du poste qui lancera le playbook sur le parc | C1, K9 |
| O4 — relevés du parc, non joués | P01 (indirect : renseigne la garde « Red Hat 9 » sans Ansible ; les valeurs que compare la garde viennent de C4 et C5), P02, P03, P08, P09, P11, P16, P17, P20, P21, P22, P24, K1, K5, K6, K7, K8, C4, C5 |
| O5 — nom du paquet qui porte le noyau démarrable sur RHEL 9 | P03, P04, K4 |
| O9 — le noyau par défaut devient-il la nouvelle version après mise à jour sur la VM d'essai ? | P08 (`UPDATEDEFAULT` du parc, renvoyé à O4) |
| O11 — `best` sur RHEL 9 | P09 |
| O14 — effet de `LC_ALL=C` | P18, P19 (présence d'une locale traduite, pas l'effet) |
| O18 — présence de l'outil sur le parc | P11, P12, P15, K2 |
| O19 — `grubby` et locale sur le parc | P11, P18 |
| O20 — formes `debug` et `rt` | P02, P03, P07, K1, K4 |
| O24 — noyau par défaut qui ne suit pas l'installation | P08 |
| O27 — `UPDATEDEFAULT` : le playbook doit-il aussi le modifier ? (décision) | P08 renseigne la décision, ne la prend pas |
| O32 — paquet « noyau » à interroger sur le parc | P03, P04, P07, K3, K4 |
| O41 — lecture de la liste `NEED_REBOOT` | P13 et sa proposition de remplacement |
| O42 — nom d'hôte visible dans les sorties | K7 |
| O43 — greffons d'abonnement de RHEL 9 | P10, P24, K2, K3, K5, K6 |
| O47 — écritures des commandes Ansible sur le poste de contrôle | K9, K10, C4, C5 |
| D3 — critère de redémarrage (règles de lecture) | P02, P14, K1, K2 |
| D10 — outil absent ; D13 — `grubby` absent | P11 |
| D12 — noyau par défaut | K3 |
