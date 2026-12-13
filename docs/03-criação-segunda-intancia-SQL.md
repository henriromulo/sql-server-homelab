# Resolução de problema na instalação do SQL Server

## Objetivo

Documentar o problema encontrado durante a tentativa de instalação de uma segunda instância do SQL Server 2019 na VM 101, registrando as verificações realizadas, a identificação do pacote MSI solicitado pelo Windows Installer e o procedimento utilizado para permitir o prosseguimento da instalação.

O procedimento foi realizado preservando a instalação existente do SQL Server e sem alterar diretamente os arquivos do cache do Windows Installer.

## Ambiente

| Item | Configuração |
|---|---|
| Máquina virtual | VM 101 |
| Nome no Proxmox | SQL01 |
| Nome no Windows | DBSRV1 |
| Sistema operacional | Windows Server 2019 Datacenter Evaluation |
| Banco de dados instalado | SQL Server 2019 Developer |
| Instância existente | Padrão |
| Nova instalação pretendida | Segunda instância do SQL Server |
| Driver ODBC identificado | ODBC Driver 17 |
| Driver OLE DB identificado | Microsoft OLE DB Driver 18.7.4.0 |

## Problema identificado

Durante a tentativa de adicionar uma segunda instância do SQL Server 2019, o Windows Installer passou a solicitar repetidamente o arquivo `msoledbsql.msi`.

A solicitação impedia o prosseguimento normal da instalação.

Inicialmente, foram verificadas as dependências relacionadas aos drivers de conexão do SQL Server. O ODBC Driver 17 estava instalado nas versões x86 e x64. Também foram instalados os pacotes redistribuíveis do Microsoft Visual C++ nas duas arquiteturas.

Foi tentada a instalação do Microsoft OLE DB Driver 19, porém a solicitação do arquivo MSI continuou ocorrendo.

## Identificação do pacote MSI

Durante a investigação, foi verificado que o Windows continuava identificando o Microsoft OLE DB Driver na versão 18.7.4.0.

O pacote MSI baixado externamente apresentou um ProductCode diferente daquele registrado no Windows Installer.

| Item | Pacote baixado | Pacote registrado |
|---|---|---|
| Produto | Microsoft OLE DB Driver for SQL Server | Microsoft OLE DB Driver for SQL Server |
| Versão | 18.7.4.0 | 18.7.4.0 |
| ProductCode | `{331567C2-6A4D-44EF-9F99-940438FECB2F}` | `{76EB75D2-CCF6-41A9-90B6-922DE9146276}` |

Por meio da consulta à propriedade `LocalPackage` do Windows Installer, foi identificado que o pacote associado ao produto registrado estava localizado em:

`C:\Windows\Installer\1bbca8.msi`

A existência do arquivo foi confirmada e suas propriedades foram verificadas, incluindo nome do produto, versão e ProductCode.

## Procedimento realizado

Foi criado um diretório auxiliar para armazenar uma cópia do pacote MSI identificado no cache do Windows Installer.

```powershell
New-Item -ItemType Directory -Path "C:\SQLDrivers\OLEDB1874_CACHE" -Force
```

O arquivo localizado no cache foi copiado para o novo diretório, utilizando o nome solicitado pelo instalador.

```powershell
Copy-Item `
    "C:\Windows\Installer\1bbca8.msi" `
    "C:\SQLDrivers\OLEDB1874_CACHE\msoledbsql.msi" `
    -Force
```

Em seguida, foi verificada a existência do arquivo copiado.

```powershell
Test-Path "C:\SQLDrivers\OLEDB1874_CACHE\msoledbsql.msi"
```

Resultado observado:

`True`

O arquivo copiado apresentou tamanho aproximado de 7,18 MB.

Quando o Windows Installer solicitou novamente o arquivo `msoledbsql.msi`, foi selecionada a cópia armazenada no diretório auxiliar.

Após a seleção, o instalador aparentemente aceitou o pacote e permitiu o prosseguimento da operação.

## Resultado obtido

A identificação do pacote MSI registrado no Windows e sua disponibilização em um diretório acessível permitiram atender à solicitação do Windows Installer.

A instalação aparentemente conseguiu avançar após a seleção do arquivo correspondente ao produto registrado.

| Validação | Resultado registrado |
|---|---|
| Verificação do ODBC Driver 17 | Concluída |
| Verificação dos pacotes Visual C++ | Concluída |
| Identificação da versão do OLE DB Driver | Concluída |
| Identificação do ProductCode registrado | Concluída |
| Localização do pacote MSI no Windows | Concluída |
| Cópia do pacote para diretório auxiliar | Concluída |
| Seleção do pacote durante a solicitação | Aceita aparentemente |
| Conclusão da instalação da segunda instância | Pendente de confirmação |
| Conexão com a segunda instância pelo SSMS | Pendente |

## Observações

O procedimento utilizou uma cópia do pacote MSI associado ao produto já registrado no Windows Installer.

O diretório `C:\Windows\Installer` não foi alterado diretamente. Também não foi realizada a desinstalação dos drivers ODBC ou OLE DB durante a tentativa de correção.

A aceitação do pacote MSI não comprova, isoladamente, que a instalação da segunda instância foi concluída corretamente.

## Próximas validações

Após a conclusão do assistente de instalação, deverão ser verificadas a criação da segunda instância, a disponibilidade dos serviços correspondentes e a possibilidade de conexão pelo SQL Server Management Studio.

Também deverá ser confirmada a continuidade do funcionamento da instância padrão já existente.

Para identificar a instância após a conexão pelo SSMS, poderá ser utilizada a seguinte consulta:

```sql
SELECT
    SERVERPROPERTY('ServerName') AS Servidor,
    SERVERPROPERTY('InstanceName') AS Instancia;
```
