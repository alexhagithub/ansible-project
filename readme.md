El proyecto tiene 3 roles:
* jdk
* tomcat
* mysql

El cual cada rol tiene sus taks, vars, handlers y template

EL proyecto tiene la siguiente estructura

├── ansible.cfg
├── group_vars
├── inventories
│   └── hosts.yml
├── playbooks
│   └── playbook.yml
├── readme.md
├── roles
│   ├── jdk
│   │   ├── defaults
│   │   │   └── main.yml
│   │   ├── handlers
│   │   │   └── main.yml
│   │   ├── meta
│   │   │   └── main.yml
│   │   ├── README.md
│   │   ├── tasks
│   │   │   └── main.yml
│   │   ├── tests
│   │   │   ├── inventory
│   │   │   └── test.yml
│   │   └── vars
│   │       └── main.yml
│   ├── mysql
│   │   ├── defaults
│   │   │   └── main.yml
│   │   ├── handlers
│   │   │   └── main.yml
│   │   ├── meta
│   │   │   └── main.yml
│   │   ├── README.md
│   │   ├── tasks
│   │   │   └── main.yml
│   │   ├── tests
│   │   │   ├── inventory
│   │   │   └── test.yml
│   │   └── vars
│   │       ├── main.yml
│   │       └── secrets.yml
│   └── tomcat
│       ├── defaults
│       │   └── main.yml
│       ├── files
│       ├── handlers
│       │   └── main.yml
│       ├── meta
│       │   └── main.yml
│       ├── README.md
│       ├── tasks
│       │   └── main.yml
│       ├── templates
│       │   └── index.html.j2
│       ├── tests
│       │   ├── inventory
│       │   └── test.yml
│       └── vars
│           └── main.yml
├── templates
│   └── tomcat.service.j2
└── vagrant
    └── vagrantfile

El *ansible.cfg* tiene una configuraciones basicas de ansible para el proyecto

el *inventories* tiene los host de las maquinas donde se desplegara. Hay deben colocar su host, user y en mi caso utilice la ruta de una llave donde enrutaba la llave de la vm de vagrant para
que se pueda conectar

Por ultimo, el playbook invoca a los 3 roles para ejecutarse y se ejecuta con el comando

ansible-playbook playbooks/playbook.yml --ask-vault-pass

Por cierto, tiene encriptado la clave de los usuarios de base de datos en roles/mysql/vars/secrets.yml

Nota: si no tiene un vm puede utilizar el fichero que esta dentro de la carpeta vagrant para que pueda crear sus vm locales y hacer la prueba.

# Comandos utiles
ansible tomcat -m ping

ansible-playbook playbooks/playbook.yml --syntax-check

ansible-playbook playbooks/playbook.yml --check --diff

ansible-playbook playbooks/playbook.yml

ansible-vault encrypt roles/mysql/vars/secrets.yml
ansible-vault rekey roles/mysql/vars/secrets.yml
ansible-vault view roles/mysql/vars/secrets.yml

ansible-playbook playbooks/playbook.yml --ask-vault-pass
ansible-playbook playbooks/playbook.yml --tags "tomcat"

vagrant up --parallel