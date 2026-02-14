
## Ansible

[Dedicated repository: CI/CD](https://github.com/GradedJestRisk/cicd-training/wiki/Ansible)

https://opensource.com/article/20/9/install-packages-ansible

https://docs.ansible.com/ansible/latest/cli/ansible-playbook.html


## Always up-to-date: topgrade

[Doc](https://github.com/topgrade-rs/topgrade)

Install
```shell
sudo apt install cargo
cargo --version
cargo install topgrade     
cat ~/.config/topgrade.toml
```

[Features](https://github.com/r-darwish/topgrade/wiki/Step-list)

Update:
 - packages
   - apt
   - flatpack
 - language-specific:
   - js: npm
   - Java: SDKman 
   - python: pip3
   - ruby
 - docker images
 - zsh

Schedule it on boot using [cron](https://askubuntu.com/questions/814/how-to-run-scripts-on-start-up).
