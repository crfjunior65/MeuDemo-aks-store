# Laboratório AKS Store Demo - Minha Jornada de Aprendizagem

## 1. Objetivo

Este repositório documenta minha jornada prática de estudo e execução do projeto de demonstração [AKS Store Demo](https://github.com/Azure-Samples/aks-store-demo). O objetivo foi aprofundar meus conhecimentos em tecnologias de nuvem e DevOps, recriando passo a passo o provisionamento da infraestrutura no Microsoft Azure e a implantação de uma arquitetura complexa de microserviços no Serviço de Kubernetes do Azure (AKS).

Este documento serve como um registro detalhado do processo, das tecnologias empregadas e dos aprendizados adquiridos, refletindo meu compromisso com o aprendizado contínuo e a aplicação prática de conceitos modernos de engenharia de software.

## 2. Arquitetura da Solução

O projeto simula uma aplicação de e-commerce baseada em uma arquitetura de microserviços poliglota, onde cada serviço é desenvolvido com a tecnologia mais adequada para sua função. A comunicação entre os serviços é gerenciada de forma assíncrona, e a infraestrutura é totalmente provisionada como código.

![Arquitetura da Demo](aks-store-demo/assets/demo-arch.png)

## 3. Tecnologias e Recursos Utilizados

O que foi de fato usado nesta execução:

- **Azure Kubernetes Service (AKS):** cluster `myAKSCluster` com 1 nó (`standard_b2ps_v2`), no grupo de recursos `myResourceGroup`, região South Central US.
- **Azure CLI (`az`):** login, criação do cluster (`az aks create`) e obtenção das credenciais (`az aks get-credentials`).
- **Kubernetes & `kubectl`:** namespace `pets` e aplicação do manifesto `aks-store-all-in-one.yaml`.
- **Aplicação de exemplo (AKS Store Demo):** microserviços em contêineres, com MongoDB e RabbitMQ rodando dentro do próprio cluster.

O projeto original da Microsoft prevê também Cosmos DB, Service Bus, Azure OpenAI, ACR, Bicep/Terraform, Helm, Kustomize, `azd` e GitHub Actions. **Nenhum desses itens foi provisionado ou usado neste laboratório.**

## 4. Jornada de Execução e Evidências

As imagens são capturas de tela do meu próprio processo. IDs de assinatura e tenant foram ocultados.

---

**1. Login na CLI do Azure e criação do cluster**
*`az login`, seleção da assinatura e `az aks create --resource-group myResourceGroup --name myAKSCluster --node-vm-size standard_b2ps_v2 --node-count 1 --generate-ssh-keys`.*
![Configuração da CLI](Imagens/cli-aks.png)

---

**2. Cluster criado no portal**
*O recurso `myAKSCluster` aparece no grupo `myResourceGroup`.*
![Cluster AKS Criado](Imagens/aks-criado.png)

---

**3. Conectando ao cluster via CLI**
*`az aks get-credentials` e primeiro acesso com `kubectl`.*
![Conectando ao AKS](Imagens/conectando-AKS-CLI.png)

---

**4. Deploy da aplicação**
*Criação do namespace `pets` e `kubectl apply` do manifesto `aks-store-all-in-one.yaml`.*
![Deploy dos Serviços](Imagens/ClusterDeplyClusterServices-CLI.png)

---

**5. Verificação dos recursos**
*`kubectl get all` no namespace da aplicação.*
![kubectl get all](Imagens/kubectl-getall.png)

---

**6. Aplicação em funcionamento**
*Frontend e backend da loja de pets respondendo.*
![Frontend da Aplicação](Imagens/FrontEnd-Pets.png)
![Backend da Aplicação](Imagens/BackEnd-Pets.png)

## 5. Principais Aprendizados

- **O Poder da Automação com `azd`:** A Azure Developer CLI abstrai uma complexidade imensa, permitindo que um ambiente completo seja provisionado com um único comando (`azd up`).
- **Flexibilidade da Infraestrutura como Código:** A possibilidade de escolher entre Bicep e Terraform para provisionar a mesma arquitetura é um grande diferencial, adaptando-se à preferência da equipe.
- **Complexidade Real de Microserviços:** Lidar com uma arquitetura poliglota, comunicação assíncrona e dependências entre serviços foi um exercício prático de grande valor.
- **Importância da Observabilidade:** A integração com o Azure Monitor desde o início é crucial para entender o comportamento de um sistema distribuído.

## 6. Próximos Passos

Com base neste estudo, meus próximos objetivos são:
- Explorar as configurações de rede avançada com o Istio, já presente no projeto.
- Aprofundar nas estratégias de monitoramento, criando dashboards e alertas customizados no Azure Monitor.
- Adicionar um novo microserviço à arquitetura, praticando a expansão do sistema.

Este projeto foi uma experiência de aprendizado fantástica e reforça minha paixão por criar e gerenciar soluções robustas, escaláveis e automatizadas na nuvem.

---

Orientador: Josue Vidal