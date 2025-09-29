# Utilise Node 18
FROM node:18

# Répertoire de travail
WORKDIR /app

# Copie des fichiers package.json
COPY package*.json ./

# Installation des dépendances
RUN npm install

# Copie du code
COPY . .

# Démarrage
CMD ["npm", "start"]

