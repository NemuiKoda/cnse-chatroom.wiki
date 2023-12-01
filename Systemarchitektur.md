# Systemarchitektur

## Übersicht
Die Systemarchitektur umfasst Frontend, Backend, Datenbank, Docker-Container, und optional Kubernetes in der Google Cloud Platform.

## Frontend
Webanwendung für die Interaktion mit Benutzern.
Erstellung und Verwaltung von Chatrooms.
Anzeige des Chatverlaufs und Benutzeraktivitäten.
...

## Backend
Controller für Anfragen vom Frontend.
Service für Geschäftslogik (Chatroom-Verwaltung, Benutzermanagement).
Datenbankzugriff über Spring Data JPA.
Sicherheit mit Authentifizierung und Autorisierung.
...

## Datenbank
Cloud SQL für die Verwaltung von Benutzerinformationen, Chatrooms und Nachrichten.
Separierung der Datenbanken für verschiedene Datenkategorien.
...

## Docker
Containerisierung der Java Spring-Anwendung.
Separate Container für Frontend und Backend.
...

## Git
Git-Repository.
Git-Actions für automatisierten Build- und Deploy-Prozess.
...

## Kubernetes (optional)
Orchestrierung der Container in Google Kubernetes Engine (GKE).
Kubernetes Secrets für sensible Informationen.
...

## Google Cloud Platform (GCP)
Cloud SQL für Datenbankverwaltung.
GKE für Kubernetes-Orchestrierung (Cloud Run)
Cloud Monitoring für Überwachung.
...