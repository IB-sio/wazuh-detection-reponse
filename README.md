# Wazuh · Détection et réponse en laboratoire

Supervision défensive de serveurs Windows et Debian, analyse des événements et vérification d’une réponse active.

## Contexte et objectif

Activités de cybersécurité sur l’entreprise fictive CUB. Sa DSI veut superviser la sécurité de deux serveurs, CubAD (Active Directory sous Windows) et CubDHCP (DHCP sous Debian), avec un serveur Wazuh et une machine Kali de test, dans un laboratoire isolé. Centraliser les événements de sécurité, repérer les configurations vulnérables, puis détecter et contrer une attaque.

## Architecture

Un serveur Debian héberge le manager Wazuh, l’indexeur et le tableau de bord. Deux agents transmettent les événements d’un contrôleur Active Directory Windows et d’un serveur DHCP Debian dans une maquette isolée.

**Technologies pratiquées** · Wazuh, Debian, Windows Server, MITRE ATT&CK.

## Réalisation

J’ai vérifié l’enregistrement des agents, étudié les contrôles de configuration SCA fondés sur CIS et appliqué des remédiations. J’ai relié des événements aux techniques MITRE ATT&CK pour qualifier les alertes.

## Tests et observations

Lors d’un test encadré, les événements SSH ont été collectés et l’alerte identifiée par sa règle et sa gravité. J’ai vérifié le blocage temporaire de la source de test par la réponse active pendant 180 secondes.

## Documentation disponible

Ce dépôt présente le travail réalisé en laboratoire. Les configurations originales et les images de machines ne sont pas fournies ici.

[Fiche du projet dans le portfolio](https://www.imraneboumaza.com/pages/realisations.html#wazuh-siem)
