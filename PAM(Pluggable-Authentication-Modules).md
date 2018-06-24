
É um sistema de bibliotecas que controlam as funções de autenticação das aplicações no sistema operacional. Sua principal funcionalidade é a de permitir uma configuração dinâmica ao administrador do sistema, permitindo a ele decidir qual método de autenticação será utilizado para cada aplicação ou grupo de aplicações.

o linux-pam separa as funções de autenticação em quatro grupos de gerência independentes: account management; authentication management; password management e session management.

account - Provê os serviços de verificação de contas como validade das senhas e controle de acesso aos serviços. este usuário tem permissão para acessar o serviço solicitado? a senha do usuário expirou?

authentication - autenticar um usuário e definir suas credenciais. não necessáriamente utilizando uma senha, pode ser via 

authenticate a user and set up user credentials. Typically this is via some challenge-response request that the user must satisfy: if you are who you claim to be please enter your password. Not all authentications are of this type, there exist hardware based authentication schemes (such as the use of smart-cards and biometric devices), with suitable modules, these may be substituted seamlessly for more standard approaches to authentication - such is the flexibility of Linux-PAM.

password - this group's responsibility is the task of updating authentication mechanisms. Typically, such services are strongly coupled to those of the auth group. Some authentication mechanisms lend themselves well to being updated with such a function. Standard UN*X password-based access is the obvious example: please enter a replacement password.

session - this group of tasks cover things that should be done prior to a service being given and after it is withdrawn. Such tasks include the maintenance of audit trails and the mounting of the user's home directory. The session management group is important as it provides both an opening and closing hook for modules to affect the services available to a user.




Referência(acessado no dia 24/06/2018):
`https://linux.die.net/man/8/pam`