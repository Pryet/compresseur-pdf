# Compresseur de PDF

Une application web qui allège les PDF directement dans le navigateur. Les fichiers ne sont envoyés sur aucun serveur.

## Pourquoi ce projet

Beaucoup de sites administratifs refusent les fichiers trop lourds, souvent au-delà de 1 ou 2 Mo. Je voulais un outil simple pour mes propres documents.

## Ce que fait l'application

- Compression « Intelligente » : les images sont allégées, le texte reste sélectionnable.
- Compression « Tout en image » : chaque page est convertie en image, utile pour les scans.
- Trois niveaux : léger, équilibré, fort.
- Contrôle du texte : certains moteurs abîment des lettres liées comme « tt » ou « ti ». L'application le vérifie et garde la version la plus légère dont le texte est intact.

## Technologies

HTML, CSS, JavaScript, WebAssembly, pdf-lib, PDF.js, pako et Ghostscript (ghostpdl-wasm).

## Lancer le projet

Ghostscript ne se charge pas si l'on ouvre le fichier d'un double-clic. Il faut un petit serveur local :

```
python3 -m http.server 8000
```

Puis ouvrir `http://localhost:8000`.

## Ma part et celle de l'IA

Le code a été écrit avec l'aide de Claude (Anthropic). J'ai défini le besoin, testé l'outil sur mes documents, comparé les résultats avec un service existant et demandé les corrections : compression insuffisante sur les petits fichiers, nom d'origine conservé, liste vidée à chaque nouvel envoi.

## Licence

AGPL-3.0, comme le moteur Ghostscript utilisé. Le moteur vient de [ghostpdl-wasm](https://github.com/okathira/ghostpdl-wasm).
