# image de base : serveur web Nginx sur Alpine Linux (légère)
FROM nginx:alpine

# notre configuration remplace celle par défaut
COPY nginx.conf /etc/nginx/conf.d/default.conf

# les fichiers de la page, dans le dossier servi par Nginx
COPY index.html client.js style.css /usr/share/nginx/html/

# port d'écoute (documentation) ; pas de CMD : l'image nginx démarre Nginx toute seule
EXPOSE 80
