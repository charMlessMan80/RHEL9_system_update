# Mise à jour système d'un parc RHEL 9 avec Ansible

> **Avertissement.** Ce playbook n'a été exécuté que sur une machine virtuelle
> d'essai AlmaLinux 9.9. Il n'a jamais été exécuté sur RHEL 9, ni sur un parc
> réel. Il met à jour des paquets, change le noyau par défaut et peut
> redémarrer la machine. Plusieurs points dont il dépend ne sont pas établis
> sur RHEL 9 : voir « Ce qui n'est pas établi ». Il est fourni sans garantie.

## Contenu

- `update.yml` : le playbook.
- `docs/releves-parc.md` : une procédure de relevés à jouer à la main.

## Ce que fait le playbook

Un seul play, sur `hosts: all`, avec `serial: 1` : une machine à la fois ; un
échec de la machine d'un lot arrête les lots suivants. Les faits Ansible sont
collectés au début (`gather_facts: true`). Les tâches, dans l'ordre :

1. Lire le noyau en cours (`uname -r`).
2. Refuser le mode check (voir « Lancement »).
3. Refuser une cible dont la famille n'est pas `RedHat` ou dont la version
   majeure n'est pas `9` (faits `os_family` et `distribution_major_version`).
4. Installer `python3-dnf-plugins-core`, qui porte le greffon
   `dnf needs-restarting`, s'il manque.
5. Installer `grubby` s'il manque.
6. Mettre à jour tous les paquets (module `dnf`, `name: "*"`,
   `state: latest`) ; les exclusions configurées dans `dnf.conf` s'appliquent.
7. Désigner le noyau installé le plus haut, par
   `dnf -q repoquery --installed --latest-limit=1` sur le paquet `kernel`.
8. Lire le noyau par défaut (`grubby --default-kernel`).
9. S'il n'est pas le noyau désigné, le fixer par défaut
   (`grubby --set-default`).
10. Relire le noyau par défaut et vérifier qu'il est le noyau désigné.
11. Interroger `dnf needs-restarting -r`. Seules deux réponses sont acceptées :
    code de retour 0 avec la phrase `Reboot should not be necessary.`, ou code
    de retour 1 avec la phrase
    `Reboot is required to fully utilize these updates.` Toute autre réponse
    fait échouer la machine.
12. Redémarrer si le critère ci-dessous est vrai.
13. Relire le noyau en cours, le noyau par défaut et
    `dnf needs-restarting -r`, qui doit alors répondre par le code de retour 0
    et la phrase `Reboot should not be necessary.`
14. Vérifier que le noyau en cours, le noyau par défaut et le noyau désigné à
    l'étape 7 sont le même.
15. Afficher un compte rendu pour la machine.

## Critère de redémarrage

La tâche `Redémarrer` porte cette condition, recopiée du playbook :

```yaml
when: >-
  update_restart_hint.rc == 1
  or update_running_path != update_default_after.stdout
```

La machine redémarre donc si `dnf needs-restarting -r` a rendu le code de
retour 1, ou si le noyau en cours n'est pas le noyau par défaut relu à
l'étape 10. Le noyau en cours est celui lu à l'étape 1, avant la mise à jour ;
les deux sont comparés sous la forme `/boot/vmlinuz-<version>`.

Le playbook ne contient qu'une tâche de redémarrage
(`ansible.builtin.reboot`). Son délai d'attente est laissé à la valeur par
défaut, notée dans un commentaire du playbook comme 600 s par phase ; la durée
réelle d'un redémarrage n'a pas été mesurée.

## Ce qu'il modifie sur une machine

- tous les paquets, mis à jour dans la limite des exclusions configurées ;
- `python3-dnf-plugins-core` et `grubby`, installés s'ils manquent ;
- le noyau par défaut, s'il n'est pas le noyau installé le plus haut ;
- un redémarrage, si le critère ci-dessus est vrai.

Sur la machine d'essai, les interrogations `dnf` faites sans élévation ont
aussi écrit dans un cache propre au compte, sous `/var/tmp`. Ce n'est pas
éprouvé sur RHEL 9.

Il ne modifie pas `UPDATEDEFAULT` (fichier `/etc/sysconfig/kernel`).

## Ce qui n'est pas établi

Sur RHEL 9 :

- les noms des paquets `python3-dnf-plugins-core` et `grubby`, relevés sur la
  machine d'essai seulement ;
- les valeurs des faits que compare la garde de l'étape 3 ; cette garde
  elle-même n'est pas validée ;
- l'effet des greffons `dnf` d'abonnement sur les interrogations `dnf` du
  playbook ;
- le mécanisme d'élévation des machines.

Partout, y compris sur la machine d'essai :

- l'effet de `LC_ALL=C`, posé sur les appels à `dnf needs-restarting -r` ;
- la durée d'un redémarrage ;
- plusieurs branches, jamais exercées : l'installation des deux paquets, un
  redémarrage déclenché par le seul code de retour 1 de
  `dnf needs-restarting -r`, le refus de la garde de l'étape 3, l'échec ou le
  dépassement du redémarrage, l'arrêt des lots suivants après un échec.

## Prérequis

- Cibles : famille `RedHat`, version majeure `9`, selon la garde de l'étape 3.
- Élévation : les tâches d'installation, de mise à jour, de `grubby` et de
  redémarrage portent `become: true`. Le playbook ne fixe pas la méthode
  d'élévation. Sur la machine d'essai, `sudo` ne demandait pas de mot de passe ;
  une élévation avec mot de passe n'a pas été essayée.
- Modules : uniquement `ansible.builtin` (`command`, `assert`, `dnf`,
  `set_fact`, `reboot`, `debug`).
- Version : les exécutions sur la machine d'essai ont été lancées avec
  `ansible-core` 2.20.7. Aucune version minimale n'est établie.

## Lancement

```sh
ansible-playbook -i <inventaire> --limit <machine> -v update.yml
```

- `<inventaire>` : l'inventaire n'est pas fourni. Il ne doit pas être versé
  dans ce dépôt ; le `.gitignore` en exclut plusieurs noms usuels.
- `--limit` : le play vise `hosts: all`. Sans `--limit`, il s'applique à
  toutes les machines de l'inventaire, une à la fois.
- `--check` est refusé : l'étape 2 fait échouer la machine, parce que
  `grubby --set-default` et le redémarrage ne peuvent pas être simulés.

## Procédure de relevés

`docs/releves-parc.md` liste des commandes à jouer à la main, une à une, sur
une machine du parc et sur le poste de contrôle, pour relever les faits dont
dépend `update.yml` et qui ne sont pas établis sur RHEL 9. Elle se joue avant
un premier lancement sur un parc ; elle dit, pour chaque commande, ce qu'elle a
écrit sur la machine d'essai et ce qu'il faut masquer avant de rapporter une
sortie.

## Identifiants dans les commentaires

Les identifiants `Dnn`, `Onn`, « Journal Lnn » et le marqueur `@VERIF` sont
expliqués dans la note en tête de `update.yml` et de `docs/releves-parc.md`.

## Licence

MIT — voir le fichier `LICENSE`.
