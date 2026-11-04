# Criar DB Home com uma imagem indisponível na Console OCI

Quando a versão desejada não aparece na Console OCI, utilize o `dbaascli` para consultar o catálogo, baixar a imagem e criar o DB Home no Exadata Cloud Infrastructure.

**Exemplo:** imagem `23.26.0.0.0`, utilizando o DBAAS CLI `26.3.1.0.0`.

> A imagem precisa estar disponível no catálogo retornado pelo `showImages`.

## 1. Acessar a VM e listar as imagens

Conecte-se via SSH como `opc` e alterne para `root`:

```bash
sudo -s
```

Liste as imagens disponíveis:

```bash
dbaascli cswLib showImages
```

Saída do exemplo, com cabeçalho e logs omitidos:

```text
1.IMAGE_TAG=23.26.4.0.0
  VERSION=23.26.4.0.0
  DESCRIPTION=26ai DB image 23.26.4.0.0
2.IMAGE_TAG=23.26.3.0.0
  VERSION=23.26.3.0.0
  DESCRIPTION=26ai DB image 23.26.3.0.0
3.IMAGE_TAG=23.26.2.0.0
  VERSION=23.26.2.0.0
  DESCRIPTION=26ai DB image 23.26.2.0.0
4.IMAGE_TAG=23.26.1.0.0
  VERSION=23.26.1.0.0
  DESCRIPTION=23ai DB image 23.26.1.0.0
5.IMAGE_TAG=23.26.0.0.0
  VERSION=23.26.0.0.0
  DESCRIPTION=23ai DB image 23.26.0.0.0
6.IMAGE_TAG=19.33.0.0.0
  VERSION=19.33.0.0.0
  DESCRIPTION=19c OCT 2026 DB Image
7.IMAGE_TAG=19.32.0.0.0
  VERSION=19.32.0.0.0
  DESCRIPTION=19c JUL 2026 DB Image
8.IMAGE_TAG=19.31.0.0.0
  VERSION=19.31.0.0.0
  DESCRIPTION=19c APR 2026 DB Image
9.IMAGE_TAG=19.30.0.0.0
  VERSION=19.30.0.0.0
  DESCRIPTION=19c JAN 2026 DB Image
10.IMAGE_TAG=19.29.0.0.0
  VERSION=19.29.0.0.0
  DESCRIPTION=19c OCT 2025 DB Image
```

Neste procedimento, será utilizada a tag `23.26.0.0.0`.

## 2. Baixar a imagem

Execute o download pela tag selecionada:

```bash
dbaascli cswlib download --imageTag 23.26.0.0.0 --product DATABASE
```

Trecho relevante da saída fornecida:

```text
Running download_image job
Image already exist at location=/var/opt/oracle/dbaas_acfs/dbnid/23.26.0.0.0
Completed download_image job
```

Arquivo informado ao final da execução:

```text
/var/opt/oracle/dbaas_acfs/dbnid/23.26.0.0.0/db23000_bits_EXA.zip
```

```text
dbaascli execution completed
```

> Neste exemplo, a imagem já existia no ambiente. A execução confirmou sua disponibilidade e informou o arquivo correspondente.

## 3. Criar o DB Home

Com a imagem disponível, execute:

```bash
dbaascli dbhome create --version 23.26.0.0.0 --imageTag 23.26.0.0.0
```

Aguarde a conclusão e registre o caminho do Oracle Home criado.

> O comando acima é o próximo passo do procedimento. A saída fornecida comprova a disponibilidade da imagem, mas não inclui a execução da criação do DB Home. Criar o DB Home não cria um banco de dados.

Ao finalizar, saia da sessão `root`:

```bash
exit
```

## Referência

[Oracle — Using the dbaascli Utility on Exadata Cloud Infrastructure](https://docs.oracle.com/en-us/iaas/exadatacloud/doc/ecs-using-dbaascli.html)
