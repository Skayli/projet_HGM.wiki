# Envoyer un message depuis mon application

Nous allons voir comment envoyer un message depuis une application.

## Etape 1 : Gestion de la permission d'accès aux fonctions de messagerie du téléphone

Tout d'abord, il faut **demander l'autorisation d'accéder aux fonctions "SMS"** à l'utilisateur lorsqu'il télécharge notre application. (Dans notre cas, il faut le faire manuellement en allant dans **paramètres>applications>MonApplication>Autorisations**)

Il suffit d'ajouter **"uses-permission android:name="android.permission.SEND_SMS"**

![Android manifest xml](https://image.noelshack.com/fichiers/2017/18/1494150747-android-manifest.png)

## Etape 2 : Gestion de l'envoi du message

Cette étape est assez simple : il suffit de **créer une méthode dans l'activité de la page.** 

![](https://image.noelshack.com/fichiers/2017/18/1494150942-sendsmsactivity.png)

Ici, notre envoi est géré par la méthode **sendSMS() qui récupère le numéro du destinataire et le message** puis utilise la fonction de messagerie du téléphone pour envoyer le SMS. On affiche ensuite un message "Toast" qui indique si le message a été envoyé ou pas.

## Le fichier XML

La partie XML est assez simple, on alterne entre TextView et TextEdit pour demander le numéro du destinataire et le message à envoyer. Le message est envoyé lorsque l'utilisateur appuie sur le bouton **"SEND SMS"**

![](https://image.noelshack.com/fichiers/2017/18/1494151623-xml-send.png)

## Résultat

On voit bien d'une part que notre message a bien été envoyé depuis notre application, et que l'on peut retrouver ce message dans le service de messagerie du téléphone.

![](https://image.noelshack.com/fichiers/2017/18/1494151793-sms-send.png)
![](https://image.noelshack.com/fichiers/2017/18/1494151854-sms-send-android.png)



