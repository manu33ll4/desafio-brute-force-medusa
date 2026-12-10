# desafio-brute-force-medusa
#  Estudo Técnico: Ataques de Força Bruta com Medusa e Estratégias de Mitigação

##  Visão Geral do Projeto
Este repositório documenta os conceitos fundamentais, a arquitetura de execução e as medidas defensivas relacionadas a ataques de força bruta (*Brute Force*) e *Password Spraying* em serviços de rede e aplicações web, utilizando a lógica da ferramenta **Medusa** em conjunto com cenários clássicos de laboratório (**Kali Linux**, **Metasploitable 2** e **DVWA**).

> **Nota de Adaptação:** Conforme previsto nas diretrizes de flexibilidade do desafio, este projeto foi estruturado como uma documentação técnica detalhada, reunindo exemplos comentados de comandos, modelos de *wordlists*, análise de comportamento dos protocolos e recomendações práticas de defesa.

---

## Observações sobre o Desenvolvimento

Este projeto foi desenvolvido com base nos conhecimentos adquiridos durante o curso de Cibersegurança da DIO, por meio de aulas, materiais de apoio e pesquisas complementares.

Devido à falta de acesso a um computador durante o período de realização do desafio, não foi possível executar os testes práticos em laboratório. Por esse motivo, os exemplos de comandos e cenários apresentados neste repositório possuem caráter ilustrativo e educacional, não representando testes efetivamente executados.

Apesar dessa limitação, foi possível aprofundar os conhecimentos sobre:

- O funcionamento dos ataques Brute Force e Password Spraying.
- A ferramenta Medusa e suas principais funcionalidades.
- Os protocolos FTP, SMB e HTTP.
- Os riscos relacionados a senhas fracas e reutilizadas.
- As principais medidas de proteção contra ataques de força bruta.

### Aprendizados e Conclusão

A realização deste desafio contribuiu para ampliar minha compreensão sobre segurança da informação e sobre a importância da proteção de credenciais em sistemas e aplicações.

Também foi possível compreender como ferramentas utilizadas em testes de segurança podem auxiliar na identificação de vulnerabilidades, desde que utilizadas em ambientes controlados e com autorização.

Este projeto representa meu primeiro contato com a documentação de um desafio prático na área de Cibersegurança e servirá como base para aprofundar meus conhecimentos e realizar experimentos em laboratório futuramente.

##  Objetivos de Aprendizagem
- Compreender o funcionamento técnico de ataques de força bruta em diferentes protocolos (**FTP**, **HTTP/Web** e **SMB**).
- Entender a sintaxe e o paralelismo da ferramenta **Medusa** em auditorias de segurança controladas.
- Diferenciar força bruta tradicional de *Password Spraying* e enumeração de usuários.
- Identificar limitações modernas (como *rate limiting*, CAPTCHA e MFA) e o risco de falsos-positivos.
- Propor contramedidas eficazes para mitigar falhas baseadas em credenciais fracas.

---

##  Fundamentos e Cenários Analisados

### 1. Força Bruta Tradicional vs. Password Spraying
- **Força Bruta Tradicional:** Testa diversas senhas contra um único usuário (ou poucos usuários). Gera alto volume de tentativas por conta e costuma acionar políticas de bloqueio rápido (*account lockout*).
- **Password Spraying:** Testa poucas senhas comuns (ex.: `123456`, `Senha@123`, `admin`) contra uma lista ampla de usuários válidos. Reduz o risco de bloqueio individual de contas e é muito utilizado em ambientes corporativos (como SMB/Active Directory).

---

### 2. Estrutura de Wordlists
A eficiência de uma auditoria de credenciais depende mais da qualidade e do contexto das listas do que apenas do tamanho bruto.

#### Exemplo de `users.txt`
```text
admin
user
msfadmin
service
guest
postgres
```

#### Exemplo de `passwords.txt`
```text
123456
admin
password
msfadmin
12345678
qwerty
```

---

##  Sintaxe e Lógica dos Comandos (Medusa)

A estrutura base do **Medusa** segue o padrão:
```bash
medusa -h <IP_ALVO> -U <LISTA_USUARIOS> -P <LISTA_SENHAS> -M <MODULO> -t <THREADS>
```

### Principais Parâmetros
- `-h` / `-H`: Define o host alvo (IP único ou arquivo com múltiplos alvos).
- `-u` / `-U`: Define um único usuário ou um arquivo de wordlist de usuários.
- `-p` / `-P`: Define uma única senha ou um arquivo de wordlist de senhas.
- `-M`: Especifica o módulo do serviço/protocolo alvo (`ftp`, `smbnt`, `http`, etc.).
- `-t`: Define o número de threads paralelas (controle de concorrência e velocidade).
- `-e ns`: Testa também senha vazia (`n`) e senha igual ao nome do usuário (`s`).

---

### Cenário A: Auditoria no Serviço FTP (Porta 21)
O protocolo FTP transmite credenciais em texto claro e não possui mecanismos nativos de bloqueio por tentativas falhas em configurações padrão.

```bash
medusa -h 192.168.56.101 -U wordlists/users.txt -P wordlists/passwords.txt -M ftp -t 4
```
- **Validação manual do acesso:**
  ```bash
  ftp 192.168.56.101
  ```

---

### Cenário B: Password Spraying no Protocolo SMB (Portas 139/445)
Em redes corporativas, o SMB é amplamente usado para compartilhamento de arquivos e autenticação.

```bash
medusa -h 192.168.56.101 -U wordlists/users.txt -p "msfadmin" -M smbnt -t 2
```
- **Por que usar `-p` (senha única) com `-U` (lista de usuários)?** Esse formato caracteriza o *Password Spraying*, testando uma senha específica em vários usuários antes de passar para a próxima.
- **Validação do acesso obtido via `smbclient`:**
  ```bash
  smbclient -L //192.168.56.101 -U msfadmin
  ```

---

### Cenário C: Automação em Formulário Web (DVWA)
Em aplicações web, a auditoria exige mapear o método da requisição (`GET` ou `POST`), o caminho do formulário, os parâmetros de entrada e a string que indica falha ou sucesso no retorno HTTP.

```bash
medusa -h 192.168.56.101 -U wordlists/users.txt -P wordlists/passwords.txt -M http -m DIR:/dvwa/vulnerabilities/brute/ -m FORM:username=^USER^\&password=^PASS^\&Login=Login -m DENY-SIGNAL:"Username and/or password incorrect."
```

---

##  Desafios Técnicos: Aplicações Web Modernas e Falsos-Positivos
1. **Proteções em Interfaces Modernas:** Sistemas atuais implementam *Rate Limiting*, bloqueio temporário por IP, CAPTCHAs, tokens anti-CSRF dinâmicos e Web Application Firewalls (WAF), inviabilizando ataques automatizados simples.
2. **Falsos-Positivos:** Ferramentas automatizadas podem interpretar redirecionamentos HTTP (`302`), páginas de erro genéricas ou bloqueios de WAF como sucesso de autenticação caso a condição de falha (`DENY-SIGNAL`) não esteja bem calibrada. A validação manual é indispensável.
3. **Papel da IA e do MFA:** Mesmo com Múltiplo Fator de Autenticação (MFA) e defesas assistidas por Inteligência Artificial, o domínio dos fundamentos permanece essencial para auditar sistemas legados, identificar serviços expostos sem MFA e compreender como falhas de configuração ocorrem na base.

---

##  Recomendações de Mitigação e Defesa
- **Política de Senhas Fortes:** Exigir comprimento mínimo adequado, complexidade e bloqueio contra senhas conhecidas em vazamentos.
- **Múltiplo Fator de Autenticação (MFA):** Implementar MFA em todos os acessos remotos, painéis administrativos e serviços críticos.
- **Bloqueio e Limitação de Tentativas (*Rate Limiting* / *Account Lockout*):** Limitar tentativas consecutivas de login por usuário e por endereço IP.
- **Desativação de Protocolos Legados:** Substituir serviços inseguros como FTP tradicional por alternativas criptografadas (SFTP/FTPS) e restringir SMBv1.
- **Monitoramento e Alertas (SIEM):** Criar regras de detecção para picos de falhas de autenticação (Eventos de falha de logon) e tentativas distribuídas.

---

## 📂 Estrutura Sugerida do Repositório
```text
├── README.md
└── wordlists/
    ├── users.txt
    └── passwords.txt
```

##  Referências
- Documentação Oficial do Kali Linux
- Documentação Oficial do Medusa
- DVWA (*Damn Vulnerable Web Application*)
- Guia de Sintaxe Markdown do GitHub
