**3.1**
| Defaut | Famille | Correction |
|---|---|---|---|
| aucun USER | Sécurité | USER node |
| ENV DB_PASSWORD=Pr3tM@tos-dev | Sécurité | Supprimé |
| COPY . . | Sécurité | .dockerignore et copie ciblée de src |
| FROM node:latest | Reproductibilité | node:22-alpine |
| RUN npm install | Reproductibilité | npm ci |
| node:latest + npm install | Performance | Image alpine et npm ci --omit=dev |
| CMD npm start | Exploitation | Forme JSON : CMD ["node", "..."] |

**3.2**
Parce que le fichier reste présent dans l'historique Git dans les anciens commits.