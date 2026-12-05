# nota-backup

Rotina de backup diário do banco da Nota Perfumaria, executada pelo GitHub Actions.

- Não há código da loja nem dados neste repositório.
- Todo dia às 03h30 (Brasília) o banco é exportado, criptografado e enviado para um armazenamento privado. A restauração é testada num banco vazio.
- Os segredos (acesso ao banco, senha de criptografia e chaves do armazenamento) ficam em Settings › Secrets and variables › Actions e não aparecem nos registros.
- O repositório é público porque, em repositório público, o GitHub Actions não cobra minutos.
