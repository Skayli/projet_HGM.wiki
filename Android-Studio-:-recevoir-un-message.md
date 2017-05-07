# Recevoir un message dans mon application

Nous allons voir comment recevoir un message dans notre application

## Etape 1 : Gestion de la permission d'accès aux fonctions de messagerie du téléphone

Tout d'abord, il faut demander **l'autorisation d'accéder aux fonctions "SMS"** à l'utilisateur lorsqu'il télécharge notre application. (Dans notre cas, il faut le faire manuellement en allant dans **paramètres>applications>MonApplication>Autorisations**)

![](https://image.noelshack.com/fichiers/2017/18/1494154816-android-manifest.png)

Il faut donc ajouter au manifest de base
   - **uses-permission android:name="android.permission.READ_SMS**
   - **uses-permission android:name="android.permission.RECEIVE_SMS"**
   - une balise **receiver** avec un filtre de priorité

## Etape 2 : Gestion de la réception des messages

La réception se fait en **deux temps**.

Il faut une classe qui étende **BroadcastReceiver**.

![](https://image.noelshack.com/fichiers/2017/18/1494155612-smsbroadcastreceiver.png)

Cette classe ne contiendra qu'une seule méthode : **onReceive()** qui permettra de récupérer les informations du message reçu (son contenu et son émetteur)

Une fois que l'on a récupérer les données du messages, il faut les afficher correctement sur la page de notre application

![](https://image.noelshack.com/fichiers/2017/18/1494155762-smsactivity-1.png)
![](https://image.noelshack.com/fichiers/2017/18/1494155860-smsactivity-2.png)

La méthode **refreshSmsInbox** sert à ré-afficher tous les messages reçu dans notre **InBox**

La methode **updateList** sert à ajouter un nouveau message.

La méthode **onItemClick** sert à afficher un message "Toast" lorsqu'on appuie sur un message dans l'application, et qui affiche les informations relative au message clické.

# Le fichier XML

Il est assez simple un TextView et une ListView

![](https://image.noelshack.com/fichiers/2017/18/1494156756-xml.png)

# Résultat

On arrive bien à afficher l'ensemble des messages reçu dans l'application. Ces messages étant ceux reçu par le téléphone et toujours accessible dans le service de message de l'appareil.

![](https://image.noelshack.com/fichiers/2017/18/1494156902-sms-recu-application-2.png)

![](https://image.noelshack.com/fichiers/2017/18/1494156946-sms-recu-android.png)
