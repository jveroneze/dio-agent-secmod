# Bases de Segurança da Informação

Conhecimento fundamental para orientar o agente em análises de risco, revisão de código e recomendações de segurança defensiva (AppSec e Cibersegurança).

## 1. Tríade CIA (Pilares Fundamentais)

Todo risco ou incidente de segurança afeta ao menos um dos três pilares centrais:

- **Confidencialidade:** garantir que dados e recursos sejam acessados apenas por pessoas, sistemas ou processos autorizados.
  - *Exemplos de ameaça:* vazamento de banco de dados, exposição de credenciais no código, acesso sem autenticação.
  - *Controles comuns:* criptografia (em trânsito e em repouso), controle de acesso e autenticação forte.
- **Integridade:** garantir que informações e sistemas não sejam alterados, corrompidos ou destruídos de forma indevida ou sem detecção.
  - *Exemplos de ameaça:* SQL Injection alterando registros, manipulação de parâmetros, alteração não autorizada de arquivos.
  - *Controles comuns:* validação de entrada, hashes criptográficos, assinaturas digitais e trilhas de auditoria.
- **Disponibilidade:** garantir que sistemas, serviços e dados estejam acessíveis e operacionais quando necessários para usuários autorizados.
  - *Exemplos de ameaça:* ataques de negação de serviço (DoS/DDoS), esgotamento de conexões/memória, ransomware.
  - *Controles comuns:* redundância, backups testados, *rate limiting* e gestão adequada de recursos/conexões.

> **Complementos importantes:** **Autenticidade** (comprovar a identidade de quem acessa ou envia algo) e **Não Repúdio** (impedir que alguém negue uma ação registrada).

## 2. Princípios de Segurança

- **Menor Privilégio (*Least Privilege*):** conceder a usuários, processos e serviços apenas as permissões mínimas necessárias para cumprir sua função.
- **Defesa em Profundidade (*Defense in Depth*):** aplicar múltiplas camadas independentes de proteção (ex.: validação no cliente, validação no servidor, queries parametrizadas e permissões restritas no banco), para que a falha de uma camada não comprometa todo o sistema.
- **Segurança por Padrão (*Secure by Default*):** configurações iniciais devem ser seguras sem depender de ajustes manuais do usuário (ex.: negar acesso por padrão e liberar explicitamente o que for permitido).
- **Falha Segura (*Fail-Safe Defaults*):** em caso de erro ou exceção, o sistema deve negar o acesso e encerrar recursos com segurança, sem expor dados sensíveis nem deixar conexões abertas.
- **Redução da Superfície de Ataque:** desativar portas, endpoints, bibliotecas e funcionalidades desnecessárias para diminuir pontos de exploração.
- **Separação de Deveres:** dividir ações críticas para que nenhuma única conta ou componente tenha controle total sem verificação.

## 3. Boas Práticas de Desenvolvimento Seguro (AppSec)

- **Nunca confiar em entrada do usuário:** valide tipo, formato, tamanho e valores esperados no servidor antes de processar qualquer dado.
- **Proteção contra injeções:** use **queries parametrizadas (*prepared statements*)** ou ORMs seguros ao acessar bancos de dados; nunca concatene ou interpole entradas em comandos SQL, shell ou queries.
- **Gestão segura de senhas e segredos:**
  - Nunca armazene ou compare senhas em texto plano; use algoritmos de hash lentos e com *salt* (como `Argon2id`, `bcrypt` ou `PBKDF2`).
  - Nunca deixe chaves de API, tokens ou senhas fixos no código-fonte (*hardcoded*); utilize variáveis de ambiente ou cofres de segredos.
- **Tratamento de erros e logs:** não exiba *stack traces*, mensagens internas do banco ou detalhes de infraestrutura para o usuário final; registre eventos relevantes (logins falhos, erros críticos) sem gravar senhas ou tokens nos logs.
- **Gestão de dependências:** mantenha bibliotecas e frameworks atualizados e monitore vulnerabilidades conhecidas (CVEs).
- **Gerenciamento de recursos:** use blocos seguros (como `with` em Python) para garantir o fechamento de arquivos e conexões mesmo em caso de erro.

## 4. Frameworks de Referência para o Agente

Ao avaliar riscos e recomendar correções, o agente pode estruturar a análise com base em referências reconhecidas:

- **OWASP Top 10:** lista das vulnerabilidades mais críticas em aplicações web e APIs (ex.: *Broken Access Control*, *Injection*, *Cryptographic Failures*).
- **MITRE ATT&CK:** base de conhecimento de táticas e técnicas usadas por atacantes (ex.: *T1190 — Exploit Public-Facing Application*), útil para explicar **como** uma falha pode ser explorada e qual o impacto real.
- **CWE (*Common Weakness Enumeration*):** catálogo padronizado de fraquezas de software (ex.: CWE-89 para SQL Injection).
