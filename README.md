# ansible-register-satellite

## Objetivo

Reseta a assinatura (subscription) do Red Hat Satellite de um servidor: remove/limpa/desregistra a assinatura atual, instala o consumer CA do Satellite e registra de novo com a activation key correta para cada grupo de servidores (RHEL Development, RHEL, nós de aplicação/infra do OpenShift, 3scale).

## Como funciona

O playbook (`register-satellite.yml`) roda, para cada grupo de hosts (`RHEL_Development`, `RHEL`, `OpenShift_AppNodes`, `OpenShift_InfraNodes`, `OpenShift_3scale`):

1. Verifica se o servidor já está registrado (`yum repolist`).
2. Remove, limpa e desregistra a assinatura atual (`subscription-manager remove --all` / `clean` / `unregister`).
3. Instala o pacote `katello-ca-consumer` do Satellite.
4. Registra o servidor com a activation key correspondente ao grupo (`redhat_subscription`).

## Requisitos

- Ansible com acesso SSH root aos servidores.
- Acesso ao servidor Satellite (`satellite01.example.local`).

## Uso

```bash
ansible-playbook -i hosts register-satellite.yml
```

Copie `hosts.example` para `hosts` e preencha os IPs/credenciais reais do seu ambiente (esse arquivo não é versionado).

## Variáveis

- `vcenter_host` / `vcenter_username` / `vcenter_password` / `datacenter` / `datastore` / `cluster` / rede (`group_vars/all`): parâmetros de uma VM de teste usada para validar o playbook, não usados pelo playbook de registro em si.

## Segurança

O arquivo `hosts` guardava senhas de root **em texto puro**, algumas ativas (não comentadas), para dezenas de servidores reais — removido do controle de versão e substituído por `hosts.example`, com IPs genericizados e senha placeholder. Hostnames internos (`altamura01.orizon.local`, o servidor Satellite; `sintra01.orizon.local`, o vCenter), o ID da organização no Satellite (`ORIZON`) e nomes de site/datastore que embutiam o nome da empresa (`Alphaville`, `3PAR-DRS-CORP01`) foram substituídos por valores genéricos. Um comentário morto com a URL de callback do Ansible Tower e um UUID (provável chave de callback) foi removido.
