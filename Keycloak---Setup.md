## Setting up a public client.

There are two different types of OpenID Connect Clients - a confidential client and a public client. Generally, one should favor confidential clients. However, as this project ought to be used as a REST API for a client-side application, we cannot use a confidential client as this would require us to setup every application with a secret - which, obviously, wouldn't remain secret then. So, a public client is the way to go for this application.

To setup a public client, visit your Keycloak instances admin page. Therefor, go to the URL you assigned your Keycloak instance (e.g. https://auth.your_domain.org). Afterwards, you want to click on "Admin console". When there, you have to choose the realm you want to use (if no other application is running on your Keycloak instance or you don't know what realms are, it is safe to assume the default "master" realm is the one to go for). Then, click on clients. There you want to create a new client. Choose a sufficient client-id (e.g. "mealtiger"). Then, you want to activate the "implicit flow", which allows the standard frontend application to properly work together with the Keycloak instance. If you want to use the REST API by itself or use a different frontend, standard flow may work for you. Then, click on save.

After that, you go to edit your client and set the parameters for "Valid redirect URIs", "Valid post logout redirect URIs" and "Web Origins". First and latter are specific to your frontend application, while "Web Origins" should always be set to "*" to allow anyone to authenticate with this client.

Et voila - your client is ready!

## Setting up client authorization

To setup administrative privileges you need to map roles to your client. To do this you want to edit your client configuration, navigate to roles and create a role with a name to your liking (you need to configure this role with the role name in the backend configuration. Default is "ADMIN"). Now, you can add users to this role and they will have admin privileges.