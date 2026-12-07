# Página da Formação NeuroPrime: site estático servido por nginx, porta 80.
# No Guara Cloud, use esta pasta como "diretório raiz" do serviço.
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY index.html /usr/share/nginx/html/index.html
COPY img /usr/share/nginx/html/img
EXPOSE 80
