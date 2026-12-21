# Simulação de Ataques de Força Bruta e Medidas de Prevenção

> Projeto prático desenvolvido para o desafio da DIO sobre auditoria de segurança em ambiente controlado utilizando **Kali Linux**, **Medusa**, **Metasploitable 2** e **DVWA**.

## ⚠️ Aviso Ético
Todos os testes descritos neste repositório foram realizados **exclusivamente em um ambiente de laboratório local e isolado** (rede *Host-Only*), com fins estritamente educacionais. Nunca execute testes de segurança em sistemas sem autorização explícita.

---

## 🎯 Objetivo
Compreender como funcionam ataques de força bruta e *password spraying* em diferentes serviços (**FTP**, **formulário web/DVWA** e **SMB**), documentar o passo a passo técnico e propor medidas práticas de prevenção e mitigação.

---

## 🖥️ Ambiente de Laboratório
Para rodar o laboratório de forma leve em uma máquina com **4 GB de RAM**, o ambiente foi adaptado da seguinte maneira:

- **Máquina atacante:** Kali Linux rodando via **WSL** (*Windows Subsystem for Linux*)
- **Máquina alvo:** Metasploitable 2 no **VirtualBox** (512 MB de RAM)
- **Rede:** *Host-Only* (rede interna isolada entre o host e a VM)
- **IP do alvo:** `192.168.56.101`
- **Ferramentas:** Nmap, Medusa e `smbclient`

*Adptação escolhida devido as limitações da máquina no qual foram executado os testes*

---

## 🔍 Reconhecimento
Primeiro foi validada a conectividade entre o Kali e o Metasploitable 2:
```bash
ping -c 3 192.168.56.101
```
![Teste de conectividade](images/01-ping.png)

Em seguida, foi feito o mapeamento das portas dos serviços do desafio com o Nmap:
```bash
nmap -sV -p 21,80,139,445 192.168.56.101
```
Resultados encontrados:
- **21/tcp (FTP):** `vsftpd 2.3.4`
- **80/tcp (HTTP):** `Apache httpd 2.2.8`
- **139/445/tcp (SMB):** `Samba smbd 3.X - 4.X`

![Scan com Nmap](images/02-nmap.png)

---

## 🧪 Cenários Testados

### 1. FTP (Força Bruta com Medusa)
Foram criadas duas wordlists simples na pasta `wordlists/` (`users.txt` e `passwords.txt`), com uma tentativa por linha.

![Wordlist de usuários](images/03-wordlist-users.png)
![Wordlist de senhas](images/04-wordlist-passwords.png)

Comando executado:
```bash
medusa -h 192.168.56.101 -U users.txt -P passwords.txt -M ftp
```
**Resultado:** credencial encontrada em `192.168.56.101`: `msfadmin` / `msfadmin` (`[SUCCESS]`).

![Teste FTP com Medusa](images/05-medusa-ftp.png)

### 2. Formulário Web (DVWA)
Acessando `http://192.168.56.101/dvwa` com nível de segurança **`low`**, foram observados os seguintes pontos ao enviar um login inválido:
- Os dados são enviados pelo método **GET**, expondo usuário e senha na própria URL.
- A comunicação ocorre em **HTTP** (sem criptografia).
- A aplicação retorna a mensagem `Username and/or password incorrect.` sem bloqueio ou atraso entre tentativas.
- A página exige um cookie de sessão (`PHPSESSID`) para acesso autenticado.

> *Print desta etapa ainda não disponível na pasta `images/`.*

### 3. SMB (Enumeração e *Password Spraying*)
Primeiro foi verificada a listagem anônima de compartilhamentos:
```bash
smbclient -L //192.168.56.101 -N
```
**Achados:**
- Login anônimo permitido (`Anonymous login successful`), expondo compartilhamentos como `print$`, `tmp`, `opt`, `IPC$` e `ADMIN$`.
- Versão antiga exposta: `Samba 3.0.20-Debian`.
- Protocolo obsoleto habilitado: **SMB1**.

![Enumeração SMB](images/06-smbclient.png)

Depois foi realizado um *password spraying* (uma única senha contra vários usuários):
```bash
medusa -h 192.168.56.101 -U users.txt -p msfadmin -M smbnt
```
**Resultado:** acesso confirmado para `msfadmin` / `msfadmin` com permissão administrativa (`ADMIN$ - Access Allowed`).

![Password Spraying SMB](images/07-medusa-smb.png)

---

## 🛡️ Medidas de Mitigação

| Serviço | Riscos observados | Recomendações |
|---------|-------------------|---------------|
| **FTP** | Credenciais padrão, tráfego sem criptografia e ausência de bloqueio | Remover senhas padrão, exigir senhas fortes, limitar tentativas (ex.: Fail2ban) e migrar para **SFTP** |
| **Web (DVWA)** | Envio via `GET`, HTTP sem HTTPS, sem limite/atraso nem token anti-CSRF | Usar método `POST`, **HTTPS**, *rate limit*/bloqueio temporário, atraso progressivo, MFA e token anti-CSRF |
| **SMB** | Portas expostas, login anônimo, versão antiga e protocolo SMB1 | Restringir portas `139`/`445` via firewall, desabilitar acesso anônimo, manter o Samba atualizado e desativar o **SMB1** (usar SMBv2/SMBv3) |

---

## 💡 Principais Aprendizados
- Portas 139 e 445: restringir o acesso com firewall e nunca expor o SMB diretamente na internet.
-Login anônimo: desativar o acesso sem autenticação (anonymous/guest) para ninguém listar compartilhamentos livremente.
-Versões antigas: manter o Samba e o sistema sempre atualizados para corrigir falhas conhecidas.
Protocolo obsoleto: desabilitar o SMB1 e usar versões mais seguras (SMBv2/SMBv3).

---

## 📁 Estrutura do Repositório
```text
├── README.md
├── wordlists/
│   ├── users.txt
│   └── passwords.txt
└── images/
    ├── 01-ping.png
    ├── 02-nmap.png
    ├── 03-wordlist-users.png
    ├── 04-wordlist-passwords.png
    ├── 05-medusa-ftp.png
    ├── 06-smbclient.png
    └── 07-medusa-smb.png
```
