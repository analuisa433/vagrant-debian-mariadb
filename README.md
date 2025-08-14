# Vagrant com Debian e MariaDB

Este repositório contém um `Vagrantfile` que configura uma máquina virtual utilizando o **Debian 12** e o banco de dados **MariaDB**. A máquina virtual será provisionada com a instalação e configuração do MariaDB, além da criação de um banco de dados de exemplo chamado `testdb`.

## Pré-requisitos

Antes de começar, você precisa ter as seguintes ferramentas instaladas:

- [Vagrant](https://www.vagrantup.com/downloads): Ferramenta para criar e configurar ambientes de desenvolvimento em máquinas virtuais.
- [VirtualBox](https://www.virtualbox.org/): Hypervisor para virtualização.

Além disso, é necessário ter uma conexão com a internet para o download da **box** do Debian e das dependências.

## Passo a Passo

### 1. Clonar o repositório

Primeiro, clone este repositório em sua máquina local:

```bash
git clone https://github.com/SEU_USUARIO/vagrant-debian-mariadb.git
cd vagrant-debian-mariadb
