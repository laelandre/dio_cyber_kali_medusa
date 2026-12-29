# 🛡️ Laboratório de Auditoria de Autenticação e Mitigação — Desafio DIO

> **Aviso Legal e Ético:** Este repositório documenta um estudo prático e acadêmico realizado exclusivamente em ambiente virtualizado, isolado (rede *Host-Only*) e controlado, utilizando máquinas intencionalmente configuradas para fins didáticos (**Kali Linux** e **Metasploitable 2 / DVWA**). O objetivo é compreender riscos de autenticação fraca e exercitar controles defensivos eficazes.

---

## 📌 Visão Geral do Projeto

Este projeto integra a formação de Cibersegurança da **Digital Innovation One (DIO)**. O laboratório analisa como serviços de rede sem políticas adequadas de proteção de credenciais ficam expostos a tentativas automatizadas de autenticação, avaliando três cenários distintos (**FTP**, **Aplicação Web / DVWA** e **SMB**) e documentando as respectivas medidas de **prevenção, detecção e mitigação (*Hardening*)**.

### 🎯 Objetivos Alcançados
- Configuração de ambiente virtualizado seguro e isolado no **Oracle VirtualBox** (*Host-Only Adapter*);
- Análise prática de mecanismos de autenticação em serviços **FTP**, **HTTP/Web** e **SMB/Samba**;
- Identificação e análise crítica de resultados (incluindo diagnóstico de falsos positivos em formulários web);
- Elaboração de recomendações defensivas alinhadas às boas práticas de segurança (OWASP e NIST).

---

## 📂 Estrutura do Repositório

```text
├── README.md             # Documentação principal e relatório de mitigação
├── passo a passo.txt     # Registro dos comandos, parâmetros e notas de execução do laboratório
├── Wordlist/
│   ├── user.txt          # Lista reduzida de usuários para validação em laboratório
│   └── pass.txt          # Lista reduzida de senhas fracas para auditoria controlada
└── images/
    ├── Maquinas/         # Evidências da configuração das VMs e rede Host-Only
    ├── FTP/              # Evidências da auditoria e validação no serviço FTP
    ├── Login Web - DVWA/ # Evidências dos testes e análise de respostas HTTP no DVWA
    └── Ataque SMB/       # Evidências da enumeração, auditoria e verificação SMB
```

---

## 🏗️ Arquitetura e Configuração do Ambiente

Para garantir isolamento total em relação à internet e à rede local, as máquinas virtuais foram configuradas no **Oracle VirtualBox** utilizando adaptadores de rede exclusiva de hospedeiro (**Host-Only Ethernet Adapter**):

```mermaid
flowchart LR
    subgraph VirtualBox - Rede Isolada Host-Only
        A["Estação de Auditoria\n(Kali Linux)"] <-->|"Tráfego Isolado de Laboratório"| B["Ambiente Vulnerável de Estudo\n(Metasploitable 2 / DVWA)"]
    end
```

| Máquina Virtual | Papel no Laboratório | Configuração de Rede |
| :--- | :--- | :--- |
| **Kali Linux** (`kali.org`) | Estação de auditoria de segurança | VirtualBox Host-Only Ethernet Adapter |
| **Metasploitable 2** (`Rapid7`) | Servidor Linux intencionalmente vulnerável para treino | VirtualBox Host-Only Ethernet Adapter |

### Evidências do Ambiente Virtualizado

**Gerenciador do VirtualBox e Isolamento Host-Only:**
![Gerenciador VirtualBox](./images/Maquinas/VM.png)

**Estação Kali Linux:**
![Máquina Kali Linux](./images/Maquinas/Kali.png)

**Servidor de Testes Metasploitable 2:**
![Máquina Metasploitable 2](./images/Maquinas/Metasploitable%202.png)

---

## 🔍 Cenários Analisados e Evidências

Para os testes controlados, foram utilizadas as listas reduzidas localizadas no diretório [`Wordlist/`](./Wordlist) (`user.txt` e `pass.txt`). O registro completo da sintaxe executada em cada etapa encontra-se documentado no arquivo [`passo a passo.txt`](./passo%20a%20passo.txt).

### Resumo dos Parâmetros Auditados
| Parâmetro / Etapa | Finalidade no Laboratório |
| :--- | :--- |
| **Definição de Alvo (`-h`)** | Especifica o endereço IP da máquina Metasploitable 2 na rede isolada *Host-Only*. |
| **Dicionários (`-U` / `-P`)** | Carrega os arquivos de usuários e senhas criados para os testes controlados. |
| **Seleção de Módulo (`-M` / `-m`)** | Define o protocolo auditado (`ftp`, `http`, `smbnt`) e parâmetros adicionais de formulário web. |
| **Controle de Concorrência (`-t`)** | Ajusta a quantidade de *threads* simultâneas para controlar a velocidade e evitar indisponibilidade do serviço. |
| **Enumeração Prévia (SMB)** | Coleta informações de contas e políticas expostas por sessões anônimas antes do teste de *password spraying*, salvando a saída em arquivo para análise. |

---

### 1. Auditoria no Serviço FTP
- **Contexto Técnico:** O servidor estudado executa o serviço legado **vsFTPd 2.3.4** sem criptografia de transporte e sem limitação de tentativas de login consecutivas.
- **Observações da Prática:** A ausência de *rate limiting* e a permanência de credenciais padrão de sistema permitiram identificar rapidamente uma conta válida e estabelecer sessão interativa no serviço FTP.
- **Risco Identificado:** Tráfego de credenciais em texto claro e inexistência de bloqueio temporário após falhas repetidas de autenticação.

**Execução da verificação de credenciais no FTP:**
![Verificação no FTP](./images/FTP/testes%20de%20força%20bruta.png)

**Validação de acesso e resposta do servidor FTP:**
![Validação de acesso FTP](./images/FTP/testando%20resultados.png)

---

### 2. Auditoria em Formulário de Autenticação Web (DVWA)
- **Contexto Técnico:** Avaliação do endpoint de autenticação da aplicação didática **Damn Vulnerable Web Application (DVWA)** hospedada no servidor de testes.
- **Análise Crítica (Diagnóstico de Falsos Positivos):**
  Durante os testes com o módulo HTTP, observou-se o retorno de múltiplos avisos de parâmetros (`Invalid method`) acompanhados de indicações de sucesso para todas as combinações testadas (**falsos positivos**).
  - **Causa técnica identificada:** O módulo `http` básico avalia códigos de status HTTP (como `HTTP 200 OK` ou redirecionamentos `302`) voltados a *HTTP Basic/Digest Auth*, enquanto formulários HTML como o do DVWA respondem com código `200 OK` mesmo quando o login falha (renderizando a página HTML com mensagem de erro e utilizando cookies de sessão `PHPSESSID` / tokens `user_token` anti-CSRF). Para formulários web baseados em `POST`, é necessário utilizar módulos específicos de formulário (`web-form`) ou ferramentas que gerenciem sessão e validem o corpo da resposta HTTP.
- **Risco Identificado:** Aplicações web sem proteção contra automação, *throttling* por sessão/IP ou tokens anti-automação ficam sujeitas a alto volume de requisições contra o banco de dados de autenticação.

**Registro da execução e avisos do módulo HTTP (Parte 1):**
![Auditoria Web DVWA Parte 1](./images/Login%20Web%20-%20DVWA/Captura%20de%20tela%202026-12-29%20115418.png)

**Análise dos falsos positivos retornados pelas respostas HTTP (Parte 2):**
![Auditoria Web DVWA Parte 2](./images/Login%20Web%20-%20DVWA/Captura%20de%20tela%202026-12-29%20115439.png)

---

### 3. Enumeração e Auditoria em Compartilhamento de Rede (SMB)
- **Contexto Técnico:** O serviço **Samba 3.0.20** ativo no servidor de laboratório permite consultas anônimas (*null sessions*), expondo informações de grupo de trabalho, compartilhamentos e contas locais.
- **Observações da Prática:**
  1. Na etapa de reconhecimento, foi possível listar informações do domínio/workgroup e identificar contas válidas do sistema devido à permissão de enumeração anônima.
  2. Em seguida, a auditoria de *password spraying* (teste de poucas senhas comuns distribuídas entre os usuários identificados) revelou credenciais válidas.
  3. A validação com cliente SMB confirmou a listagem dos compartilhamentos disponíveis no servidor (`print$`, `tmp`, `opt`, `IPC$` e `ADMIN$`) e reconexão via protocolo legado **SMBv1**.
- **Risco Identificado:** Exposição anônima de usuários, uso do protocolo obsoleto SMBv1 e utilização de credenciais padrão sem política de complexidade.

**Etapa 1 — Enumeração de usuários e políticas no serviço SMB:**
![Enumeração SMB](./images/Ataque%20SMB/utilizando%20o%20enum4linux.png)

**Etapa 2 — Auditoria de credenciais no protocolo SMB:**
![Auditoria SMB](./images/Ataque%20SMB/rodando%20medusa.png)

**Etapa 3 — Validação da listagem de compartilhamentos com cliente SMB:**
![Validação de compartilhamentos SMB](./images/Ataque%20SMB/testando%20usuario%20e%20senha%20que%20achamos%20no%20medusa.png)

---

## 🛡️ Medidas de Prevenção e Mitigação (Blue Team)

A partir das vulnerabilidades observadas nos três cenários, destacam-se as contramedidas essenciais para proteger ambientes corporativos reais:

### 1. Controles Gerais de Identidade e Acesso
- **Autenticação Multifator (MFA):** Implementar segundo fator de autenticação, neutralizando o impacto de senhas fracas ou vazadas.
- **Eliminação de Credenciais Padrão e Políticas de Complexidade:** Alterar todas as contas padrão antes da entrada em produção e exigir senhas longas verificadas contra listas de senhas comprometidas (**NIST SP 800-63B**).
- **Política de Bloqueio de Conta (*Account Lockout*):** Configurar bloqueio temporário após um número reduzido de falhas consecutivas, equilibrando segurança e disponibilidade para evitar negação de serviço por bloqueio em massa.

### 2. Hardening Específico por Serviço

| Serviço | Medidas Técnicas Recomendadas |
| :--- | :--- |
| **FTP** | Desativar o FTP em texto claro e migrar para **SFTP (SSH)** ou **FTPS (TLS)**; priorizar autenticação por chaves públicas; desabilitar login de contas privilegiadas (`root`/`admin`) e configurar **Fail2Ban** para banimento automático de IPs abusivos. |
| **Aplicações Web** | Aplicar *Rate Limiting* e *exponential backoff* em rotas de login (via aplicação, proxy reverso ou **WAF**); utilizar tokens anti-CSRF por requisição; padronizar mensagens e tempos de resposta para impedir enumeração de usuários. |
| **SMB / Samba** | Desativar sessões nulas (`restrict anonymous = 2` no Samba / políticas GPO no Windows); desabilitar completamente o protocolo legado **SMBv1**; exigir assinatura digital de pacotes (*SMB Signing*) e restringir as portas `139` e `445` via firewall apenas a sub-redes estritamente necessárias. |

### 3. Monitoramento e Detecção (SIEM / SOC)
- **Correlação de Logs:** Monitorar picos de falhas de autenticação originados de um único IP ou distribuídos horizontalmente entre múltiplas contas (*password spraying*).
- **Alertas de Sessão Anônima:** Gerar alertas imediatos para tentativas de enumeração anônima em serviços de diretório e compartilhamento.

---

## 📚 Conclusão e Aprendizados

A construção deste laboratório permitiu vivenciar na prática tanto a perspectiva de auditoria quanto a importância da defesa em profundidade. Além de evidenciar o impacto crítico de protocolos legados (FTP puro e SMBv1), sessões anônimas e credenciais padrão, o estudo reforçou a necessidade de analisar criticamente a saída das ferramentas de segurança — como demonstrado na identificação dos falsos positivos durante os testes em formulário HTTP no DVWA.

---

## 🔗 Referências e Documentações Oficiais

- [Kali Linux – Site Oficial](https://www.kali.org/)
- [Metasploitable 2 – Documentação Rapid7](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [DVWA – Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Medusa – Documentação Oficial](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap – Manual Oficial](https://nmap.org/book/)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [GitHub Quick Start – DIO](https://github.com/digitalinnovationone/github-quickstart)
