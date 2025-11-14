# Nuvem privada com Kubernetes

Servidores (máquinas virtuais):

1. `k8s-0.sj.ifsc.edu.br`;
1. `k8s-1.sj.ifsc.edu.br`;
1. `k8s-2.sj.ifsc.edu.br`.

Domínio para os serviços: `k8s.sj.ifsc.edu.br`.

Referências: [documentação oficial](https://kubernetes.io/docs/).

## Definições

1. Controlador do _cluster_: `k8s-0.sj.ifsc.edu.br`.
1. CRI escolhido: `containerd`.
1. Faixas da rede interna dos _pods_: `10.0.0.0/16` e `fc00::/48`.
1. Faixas da rede interna dos serviços: `10.1.0.0/16`e `fc00:1::/112`.

Em ambos os casos, ver [RFC 1918](https://datatracker.ietf.org/doc/html/rfc1918) e [RFC 4193](https://datatracker.ietf.org/doc/html/rfc4193).

## Dupla pilha IP

Em todas as máquinas, ativar o repasse de pacotes entre interfaces (_forwarding_):

```sh
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-k8s.conf
echo 'net.ipv6.conf.all.forwarding=1' | sudo tee -a /etc/sysctl.d/99-k8s.conf
sudo sysctl --system
```

## Atualização de pacotes

Em todas as máquinas, atualizar o sistema:

```sh
sudo apt update
sudo apt upgrade
sudo apt autoremove
sudo apt clean
```

## Pacotes básicos

Em todas as máquinas, instalar os pacotes básicos de sistema:

```sh
sudo apt install -y apt-transport-https ca-certificates curl gpg
```

## Instalação de CRI

Em todas as máquinas, instalar o `containerd`:

```sh
sudo apt install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/^\(\s*SystemdCgroup = \).*/\1true/' /etc/containerd/config.toml
sudo sed -i 's/^\(\s*sandbox_image = \).*/\1"registry.k8s.io\/pause:3.10.1"/' /etc/containerd/config.toml
sudo systemctl restart containerd
```

## Instalação dos aplicativos básicos do Kubernetes

Em todas as máquinas, instalar os aplicativos:

```sh
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.34/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.34/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable --now kubelet
```

## Criação do _cluster_

Apenas na máquina `k8s-0`, criar o _cluster_:

```sh
sudo kubeadm init --v=5 --control-plane-endpoint=k8s-0.sj.ifsc.edu.br --pod-network-cidr=10.0.0.0/16,fc00::/48 --service-cidr=10.1.0.0/16,fc00:1::/112
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

O comando `kubeadm` gerará, ao final, o comando a ser usado no próximo passo, de associação ao _cluster_. Caso essa informação seja perdida, é possível criar outro _token_ com o comando:

```sh
kubeadm token create --print-join-command
```

## Associação ao _cluster_

Apenas nas máquinas `k8s-1`e `k8s-2`:

```sh
kubeadm join k8s-0.sj.ifsc.edu.br:6443 --token <token> \
	--discovery-token-ca-cert-hash <hash>
```

onde `<token>` e `<hash>` são valores gerados dinamicamente no controlador `k8s-0`.

## Atribuição de papel

Apenas na máquina `k8s-0`, listar os nomes do nós:

```sh
kubectl get nodes
```

Ainda apenas na máquina `k8s-0`, aplicar o papel para cada _worker_:

```sh
kubectl label nodes <node> node-role.kubernetes.io/worker=worker
```

## Próximos passos

Escolher o CNI. Ver a lista de [*add-ons*](https://kubernetes.io/docs/concepts/cluster-administration/addons/).
