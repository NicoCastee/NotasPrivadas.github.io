# Respaldos de las notas privadas

Cada 10 días se guarda acá una copia de la página de notas privadas de Claude
(https://claude.ai/artifact/NgaM9XwEmZHaAGgN8ZXTwU):

- `AAAA-MM-DD.tar.gz.enc`: todas las notas (`notas.json`, exactamente como están en la base de la página)
  y el código de la página (`index.html`).

Están cifrados con la contraseña de las notas. Para abrir uno:

    openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -in AAAA-MM-DD.tar.gz.enc -out respaldo.tar.gz
    tar -xzf respaldo.tar.gz

Para restaurar, pedile a Claude que cargue `notas.json` de nuevo en la página.
