# Winix SDK

SDK mobile d’attribution et de transmission d’événements pour les applications partenaires de Winix.

## État du projet

Le SDK est en cours de développement. Aucune version stable ni aucun paquet à installer n’est disponible dans ce dépôt pour le moment.

## Fonctionnement

Le SDK est conçu pour fonctionner de manière passive dans l’application partenaire : il n’affiche aucune interface, ne déclenche aucune demande de permission et n’ouvre aucune autre application.

Il transmet les événements déclarés par l’application et les signaux d’attribution autorisés par sa configuration. Les événements sont conservés localement en cas d’indisponibilité du réseau, puis envoyés lorsque les conditions le permettent. Le serveur Winix décide de leur attribution.

## Plateformes prévues

- Android
- iOS
- React Native et Expo avec un build natif

## Distribution

Ce dépôt accueillera la documentation d’intégration, les notes de version et les références des paquets distribués lorsque ceux-ci seront disponibles.

Le code original du SDK est propriétaire. La disponibilité d’un paquet ne constitue pas une autorisation de redistribution de ses sources.
