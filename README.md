# Tender Management System

A Java command-line application for companies to publish tenders and vendors to place bids. It uses Hibernate/JPA and MySQL to store vendor, tender, and bid records.

## Features

- Administrator: view vendors, create tenders, inspect bids, and assign a tender to a vendor
- Vendor: register, update a profile, browse tenders, place bids, search by tender ID, and view bid history
- Separate admin and vendor menus in the CLI

```mermaid
flowchart LR
  Admin --> Tender
  Vendor --> Bid
  Bid --> Tender
  Tender --> Assignment
  Assignment --> Vendor
```

## Tech stack

Java 17, Maven, Hibernate/JPA, MySQL, and a console interface. The code is in `Tender24x7/src/main/java`.

## Run locally

1. Install Java 17, Maven, and MySQL. Create a database named `tendercompany`.
2. Configure your local MySQL URL, username, and password in `Tender24x7/src/main/resources/META-INF/persistence.xml`. Keep personal credentials out of commits.
3. From the `Tender24x7` directory, run `mvn compile exec:java -Dexec.mainClass=com.tender.MainUi.MainUi`.
4. Use the console menu to select administrator or vendor actions.

The built-in admin login is a demonstration flow; use proper credential storage and authentication before any real deployment.

[Project walkthrough](https://drive.google.com/drive/folders/1zSdU5iXiAqwAytG3SD2yxRAIe_v1XnBf?usp=sharing)
