# SDN/NFV — cœur 5G conteneurisé et découpage en tranches (TP5)

Projet de synthèse du module SDN et NFV : déploiement d'un cœur de réseau 5G autonome (SA) dans des conteneurs, avec deux tranches de réseau (network slicing) isolées.

## Contexte
Projet TP5, SDN et NFV, Master 2 SRT (ESP/UCAD), 2025-2026. Encadrant : Mr Sadio.

## Ce qui a été fait
- **Théorie** :
  - architecture orientée services (SBA) du cœur 5G ;
  - séparation entre plan de contrôle (AMF, SMF) et plan utilisateur (UPF) ;
  - identifiants de tranche (SST, SD).
- **Déploiement** : Open5GS (cœur 5G) et UERANSIM (station de base et terminal simulés) dans des conteneurs Docker, sous ComNetsEmu.
- **Deux tranches de réseau**, chacune avec son UPF :

| Tranche | SST | Débit | UPF |
|---|---|---|---|
| Internet | 1 | 2 Mbit/s | `upf_cld`, éloigné (latence plus élevée) |
| MEC (edge) | 2 | 10 Mbit/s | `upf_mec`, de proximité (latence plus faible) |

- **Mesures** : débit et latence sur chaque tunnel du terminal, puis comparaison avec et sans SDN.

## Résultats
| Mesure | Tranche Internet | Tranche MEC |
|---|---|---|
| Latence moyenne | ~165 ms | ~53 ms |
| Débit mesuré (débit configuré) | ~2,29 Mbit/s (2) | ~11,2 Mbit/s (10) |
| Perte de paquets | 0 % | 0 % |

Les deux tranches coexistent sur la même infrastructure sans interférence. La tranche MEC tire parti de son UPF de proximité.

![Cœur 5G conteneurisé](captures/1.png)

## Contenu
- `docs/` : rapport (28 pages).
- `captures/` : captures du déploiement et des mesures.

## Licence
Contenu rédactionnel — tous droits réservés.
