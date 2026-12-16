# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

## 1. Apresentação

Este projeto foi desenvolvido como parte de um desafio prático da DIO. O objetivo foi estudar, em um laboratório controlado, reconhecimento de serviços, enumeração de usuários e testes de autenticação com Kali Linux, Medusa e máquinas vulneráveis.

Foram documentados testes nos serviços FTP e SMB, além de uma tentativa de automação HTTP no DVWA. Todos os testes foram realizados em máquinas virtuais próprias, conectadas em uma rede isolada, para fins exclusivamente educacionais.

> **Escopo:** execute estes procedimentos somente em sistemas próprios ou com autorização explícita. Não exponha Metasploitable 2 ou DVWA à internet. As capturas contêm credenciais de laboratório; revise ou oculte esses dados antes de tornar o repositório público.

## 2. Ferramentas utilizadas

- **Kali Linux:** sistema utilizado para executar as ferramentas de segurança.
- **Metasploitable 2:** máquina virtual vulnerável utilizada como alvo.
- **VirtualBox:** software de virtualização.
- **Medusa:** ferramenta utilizada para testar autenticações nos serviços do laboratório.
- **Nmap:** ferramenta utilizada para identificar portas e serviços.
- **Enum4linux:** ferramenta utilizada para enumerar informações SMB.
- **DVWA:** aplicação web vulnerável utilizada no exercício de autenticação HTTP.
- **smbclient:** ferramenta utilizada para consultar compartilhamentos SMB.

## 3. Configuração do ambiente

O ambiente foi configurado com duas máquinas virtuais no VirtualBox:

- Kali Linux: máquina de auditoria.
- Metasploitable 2: máquina de laboratório usada como alvo.

Foi utilizado um adaptador de rede **Host-Only**, mantendo a comunicação entre as VMs em uma rede isolada. O endereço registrado para o alvo foi `192.168.56.102`; confirme o IP atual antes de repetir os comandos.

![Imagem 1 — VMs configuradas no VirtualBox](imagens/01-virtualbox-vms.png)

## 4. Reconhecimento com Nmap

Foi realizada uma varredura para identificar portas abertas e serviços disponíveis:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.102
```

A captura registra os seguintes serviços:

| Porta | Serviço identificado |
|---|---|
| 21 | FTP |
| 22 | SSH |
| 80 | HTTP |
| 139 | NetBIOS-SSN/SMB |
| 445 | SMB |

![Imagem 2 — Resultado do Nmap e início dos testes FTP](imagens/02-nmap-e-medusa-ftp.png)

## 5. Teste de autenticação no FTP

Foram criadas listas pequenas de usuários e senhas para o laboratório (`users.txt` e `pass.txt`). Em seguida, o Medusa foi executado contra o serviço FTP:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6
```

A saída do teste registrou uma autenticação aceita pelo FTP. A captura seguinte documenta a validação manual da sessão. As credenciais aparecem nas evidências e não são repetidas no texto.

![Imagem 3 — Saída do Medusa e validação da autenticação FTP](imagens/03-validacao-ftp.png)

## 6. Teste de autenticação HTTP com DVWA

O DVWA foi acessado no endereço `http://192.168.56.102/dvwa/login.php`. A captura do Medusa mostra avisos `Invalid method` para os parâmetros `PAGE`, `FORM` e `FAIL=Login failed`. Portanto, essa execução **não comprova** que a automação HTTP funcionou; as mensagens `ACCOUNT FOUND` da mesma execução não devem ser consideradas resultado validado.

As imagens também registram o formulário e uma sessão autenticada no DVWA. A sessão no navegador, por si só, não demonstra que o login foi obtido pela tentativa automatizada. Para repetir esse exercício, é necessário configurar o módulo HTTP conforme a versão do Medusa e validar o resultado manualmente no DVWA.

![Imagem 4 — Tentativa HTTP com configuração inválida no Medusa](imagens/04-tentativa-dvwa-medusa.png)

![Imagem 5 — Formulário de login do DVWA](imagens/05-formulario-dvwa.png)

![Imagem 6 — Página inicial do DVWA com sessão autenticada](imagens/06-dvwa-logado.png)

## 7. Enumeração SMB com Enum4linux

O Enum4linux foi utilizado para consultar informações do serviço SMB:

```bash
enum4linux -a 192.168.56.102 | tee enum4_output.txt
```

As capturas registram informações do workgroup `WORKGROUP`, contas, usuários e identificadores SID. A leitura do arquivo gerado também aparece nas evidências; uma captura mostra a saída com códigos de cor e sequências de escape ao tentar visualizá-la.

![Imagem 7 — Informações do workgroup e do servidor](imagens/07-enum4linux-workgroup.png)

![Imagem 8 — Contas identificadas e seção de compartilhamentos](imagens/08-enum4linux-contas-e-shares.png)

![Imagem 9 — Enumeração de usuários e identificadores SID](imagens/09-enum4linux-sids.png)

![Imagem 10 — Tentativa de leitura do arquivo de saída](imagens/10-leitura-saida-enum4linux.png)

![Imagem 11 — Saída do Enum4linux com códigos de cor](imagens/11-saida-enum4linux-com-cores.png)

## 8. Password spraying e consulta SMB

Depois da enumeração, foram usadas listas pequenas de usuários e senhas para o teste SMB com Medusa. A captura mostra uma autenticação aceita no laboratório e a indicação de acesso permitido ao compartilhamento administrativo `ADMIN$`.

```bash
medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spay.txt -M smbnt -t 2 -T 50
```

O nome `senhas_spay.txt` acima corresponde ao arquivo mostrado na captura. Confira e mantenha o mesmo nome usado no seu terminal ao repetir o comando.

A listagem de compartilhamentos com `smbclient` está documentada na última imagem. As credenciais exibidas são exclusivas do ambiente vulnerável de treinamento e não devem ser reutilizadas.

![Imagem 12 — Tentativa de password spraying SMB com Medusa](imagens/12-medusa-smb-spraying.png)

![Imagem 13 — Compartilhamentos SMB consultados com smbclient](imagens/13-smbclient-shares.png)

## 9. Medidas de prevenção

- Usar senhas fortes e exclusivas, evitando padrões previsíveis e reutilização.
- Aplicar limitação ou bloqueio progressivo após tentativas repetidas de autenticação.
- Usar autenticação multifator quando disponível.
- Monitorar falhas de login e alertar sobre tentativas anormais.
- Restringir FTP e SMB por firewall e segmentação de rede; preferir SFTP a FTP sem criptografia.
- Desabilitar serviços e contas desnecessários e manter sistemas e aplicações atualizados.
- Desabilitar SMBv1 quando não for necessário e revisar permissões de compartilhamentos.
- Manter DVWA e outras aplicações vulneráveis somente em laboratório isolado.

## 10. Conclusão

A atividade permitiu praticar reconhecimento de serviços, enumeração SMB e testes controlados de autenticação em FTP e SMB. As capturas documentam as etapas e os resultados observados no laboratório.

O exercício com DVWA também mostrou a importância de interpretar a saída das ferramentas com cuidado: a configuração HTTP registrada apresentou métodos inválidos, portanto não permite afirmar que o Medusa autenticou no DVWA. Em um teste de segurança, validar evidências e relatar limitações faz parte do resultado.

---

**Projeto desenvolvido para fins educacionais — DIO.**

