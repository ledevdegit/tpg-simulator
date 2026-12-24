# TPG Genève Simulator

Simulateur 3D non officiel des tramways des Transports publics genevois, jouable dans le navigateur.

> Projet de fan à but pédagogique et récréatif, sans affiliation avec les TPG.

## Objectif

Reproduire Genève avec des données géographiques réelles et permettre de conduire un tramway TPG dans la ville :

- bâtiments et relief à partir d'OpenStreetMap, de Swisstopo et des données ouvertes genevoises ;
- lignes, rails et arrêts de tramway réels ;
- conduite, portes, cameras et interface de service ;
- cycle jour/nuit et conditions météo.

## Lancer le projet

```bash
npm start
```

Puis ouvrir `http://localhost:8000`.

## Sources de données

- [OpenStreetMap](https://www.openstreetmap.org/copyright), licence ODbL 1.0.
- [Swisstopo](https://www.swisstopo.admin.ch) et [geo.admin.ch](https://api3.geo.admin.ch).
- [SITG Genève](https://sitg.ge.ch/donnees/cad-batiment-horsol), open data du canton de Genève.

Les mentions de licences seront complétées avec les sources effectivement utilisées.
