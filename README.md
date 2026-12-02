# Mise à jour système RHEL 9 avec Ansible

Playbook qui met à jour les paquets d'un parc RHEL 9, fixe par défaut le
noyau installé le plus haut et ne redémarre que si c'est nécessaire.

> **Avertissement.** Exécuté uniquement sur une machine virtuelle d'essai
> AlmaLinux 9.9, jamais sur RHEL 9 ni sur un parc réel : à valider avant usage.

## Ce que fait le playbook

Une machine à la fois (`serial: 1`) :

- refuse le mode check et toute cible hors famille `RedHat` version 9 ;
- installe `python3-dnf-plugins-core` (pour `dnf needs-restarting`) et
  `grubby` s'ils manquent ;
- met à jour tous les paquets ; les exclusions de `dnf.conf` s'appliquent ;
- fixe par défaut le noyau installé le plus haut (`grubby --set-default`)
  s'il ne l'est pas déjà, puis le relit ;
- redémarre si le critère ci-dessous est vrai ;
- vérifie qu'à la fin le noyau en cours, le noyau par défaut et le noyau
  installé le plus haut sont le même, et que `dnf needs-restarting -r` ne
  demande plus de redémarrage.

Il ne modifie pas `UPDATEDEFAULT` (`/etc/sysconfig/kernel`).

## Critère de redémarrage

```yaml
when: >-
  update_restart_hint.rc == 1
  or update_running_path != update_default_after.stdout
```

La machine redémarre, une seule fois, si `dnf needs-restarting -r` rend le
code 1, ou si le noyau en cours au début du play n'est pas le noyau par défaut
relu après correction.

## Prérequis

- Cibles : famille `RedHat`, version majeure `9`.
- Élévation : les tâches d'installation, de mise à jour, de `grubby` et de
  redémarrage utilisent `become: true`.
- Modules : uniquement `ansible.builtin`.

## Lancement

```sh
ansible-playbook -i <inventaire> --limit <machine> -v update.yml
```

- Le play vise `hosts: all` : sans `--limit`, il s'applique à toutes les
  machines de l'inventaire, une à la fois.
- `--check` est refusé : `grubby --set-default` et le redémarrage ne peuvent
  pas être simulés.

## Licence

MIT — voir le fichier `LICENSE`.
