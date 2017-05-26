# Créer une conversation

Nous allons voir comment créer deux pages pour gérer une conversation, à la manière de l'application SMS de base.

## Prérequis

Pour pouvoir créer cette conversation, il va nous falloir 2 classes :

### Les Constructeurs

   -Une pour enregistrer les SMS

![](https://image.noelshack.com/fichiers/2017/21/1495777344-smsdata1.png)

_Ici nous avons 2 constructeurs afin de pouvoir faire le lien avec le nom du contact correspondant plus tard._


   -Une pour enregistrer les contacts

![](https://image.noelshack.com/fichiers/2017/21/1495777346-contactdata.png)

### Les Méthodes

   -Dans la classe SMS, nous avons besoin d'une méthode qui permettra de récupérer tous les messages :

    public static ArrayList<SmsData> getAllSMS(ContentResolver cr) {

        ArrayList<SmsData> mesSms = new ArrayList<SmsData>();
        SmsData mySMS;

        Uri uri = Uri.parse("content://sms");

        Cursor cursor = cr.query(uri,null , null, null, "thread_id , date ASC");

        if (cursor.moveToFirst()) {

            for (int i = 0; i < cursor.getCount(); i++) {

                String id = cursor.getString(cursor.getColumnIndex("thread_id"))
                        .toString();
                String body = cursor.getString(cursor.getColumnIndex("body"))
                        .toString();
                String number = cursor.getString(cursor.getColumnIndex("address"))
                        .toString();
                String date = cursor.getString(cursor.getColumnIndex("date"))
                        .toString();
                Date smsDayTime = new Date(Long.valueOf(date));
                String type = cursor.getString(cursor.getColumnIndex("type"))
                        .toString();
                String typeOfSMS = null;
                switch (Integer.parseInt(type)) {
                    case 1:
                        typeOfSMS = "Reçu";
                        break;

                    case 2:
                        typeOfSMS = "Envoyé";
                        break;

                    case 3:
                        typeOfSMS = "Brouillon";
                        break;
                }

                number = number.replace(" ","");

                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP) {
                    number = PhoneNumberUtils.formatNumber(number, Locale.getDefault().getCountry());
                } else {
                    number = PhoneNumberUtils.formatNumber(number);
                }

                mySMS = new SmsData(number, body, smsDayTime, typeOfSMS);

                mesSms.add(mySMS);

                cursor.moveToNext();
            }

        }
        cursor.close();

        return mesSms;
    }

_On parcourt tous les SMS enregistré dans le téléphone en fonction de l'ID de la conversation (déjà initialisée dans l'appareil) et de la date. On les enregistre dans une ArrayList que l'on pourra manipuler après._

   -Pour les contacts, on utilisera 2 méthodes à peu près similaires :

    public static ArrayList<ContactData> getAllContacts(ContentResolver cr) {

        ArrayList<ContactData> allContacts = new ArrayList<ContactData>();

        Cursor cur = cr.query(ContactsContract.Contacts.CONTENT_URI,
                null, null, null, null);

        if (cur.getCount() > 0) {
            while (cur.moveToNext()) {
                ContactData contact = null;

                String id = cur.getString(cur.getColumnIndex(ContactsContract.Contacts._ID));
                String name = cur.getString(cur.getColumnIndex(ContactsContract.Contacts.DISPLAY_NAME));
                if (Integer.parseInt(cur.getString(cur.getColumnIndex(ContactsContract.Contacts.HAS_PHONE_NUMBER))) > 0) {

                    // get the phone number
                    Cursor pCur = cr.query(ContactsContract.CommonDataKinds.Phone.CONTENT_URI, null,
                            ContactsContract.CommonDataKinds.Phone.CONTACT_ID + " = ?",
                            new String[]{id}, null);
                    while (pCur.moveToNext()) {
                        String phone = pCur.getString(
                                pCur.getColumnIndex(ContactsContract.CommonDataKinds.Phone.NUMBER));

                        phone = phone.replace(" ","");
                        
                        //Ici, on change le format du String phone en numero de téléphone local.
                        //On utilise un IF car la première version n'est pas supportée en dessous de la version LOLLIPOP
                        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP) {
                            phone = PhoneNumberUtils.formatNumber(phone, Locale.getDefault().getCountry());
                        } else {
                            phone = PhoneNumberUtils.formatNumber(phone);
                        }

                        contact = new ContactData(id, name, phone);
                    }

                    pCur.close();
                }

                allContacts.add(contact);
            }
        }
        return allContacts;
    }

-------------------------------------------------------------------------------------------

    public static String getContactName(ArrayList<ContactData> mesContacts, String number) {
        String contactName = null;

        for(int i=0; i<mesContacts.size(); i++) {
            if(mesContacts.get(i).getNumber().equals(number)) {
                contactName = mesContacts.get(i).getName();
            }
        }

        return  contactName;
    }
_Cette méthode permet de retrouver facilement un nom de contact via son numéro associé_

## Affichage du dernier SMS

Maintenant qu'on a tous les SMS rangés dans une ArrayList, on veut afficher le dernier message reçu pour chaque contact et rangé par date, du plus récent au plus ancien.

    public void AfficherDernierSms() {

        lastSms.clear();
        arrayAdapter.notifyDataSetChanged();

        Log.e("debug","affichage dernier sms");

        for(int i=0; i<mesSms.size(); i++) {
            dernierSms = new SmsData(ContactData.getContactName(mesContacts, mesSms.get(i).getNumber()), mesSms.get(i).getNumber(), mesSms.get(i).getBody(), mesSms.get(i).getDate(), mesSms.get(i).getType());
            lastSms.add(dernierSms);
        }

        ArrayList<String> usedContact = new ArrayList<String>();
        boolean userExiste;

        Collections.sort(lastSms, new Comparator<SmsData>() {
            @Override
            public int compare(SmsData o1, SmsData o2) {
                return o1.getDate().compareTo(o2.getDate());
            }
        });

        for(int j = lastSms.size()-1 ; j>=0 ; j--) {
            userExiste = false;
            if(usedContact.size() == 0) {
                arrayAdapter.add(lastSms.get(j));
                usedContact.add(lastSms.get(j).getContact());
            } else {
                for(int k=0; k<usedContact.size(); k++) {
                    if(lastSms.get(j).getContact() == usedContact.get(k)) {
                        userExiste = true;
                    }
                }

                if(!userExiste) {
                    arrayAdapter.add(lastSms.get(j));
                    usedContact.add(lastSms.get(j).getContact());
                }
            }
        }
    }

        //On affiche le premier SMS trouvé pour chaque contact (celui-ci étant le plus récent)
        //Sinon, on ne fait rien
        for(int j = lastSms.size()-1 ; j>=0 ; j--) {
            userExiste = false;
            if(usedContact.size() == 0) {
                arrayAdapter.add(lastSms.get(j));
                usedContact.add(lastSms.get(j).getContact());
            } else {
                for(int k=0; k<usedContact.size(); k++) {
                    if(lastSms.get(j).getContact() == usedContact.get(k)) {
                        userExiste = true;
                    }
                }

                if(!userExiste) {
                    arrayAdapter.add(lastSms.get(j));
                    usedContact.add(lastSms.get(j).getContact());
                }
            }
        }
    }

Ce qui nous donne ceci :

![](https://image.noelshack.com/fichiers/2017/21/1495782605-capture.png)

## Affichage de la conversation avec un contact

Pour cela, il suffit juste d'implementer onItemClickListener : on peut récupérer les objets stockés dans notre ListView

    @Override
    public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
        String number = arrayAdapter.getItem(position).getNumber();

        Intent ConversationActivity = new Intent(this, ConversationActivity.class);
        ConversationActivity.putExtra("number", number);
        startActivityForResult(ConversationActivity,1);
        overridePendingTransition(0,0);
    }

_On passe le numéro du contact dans la prochaine activité qui nous sert à afficher la conversation_

On affiche donc la conversation de cette manière :

    public void AfficherConversation(String number) {

        for(int i = 0; i<mesSms.size(); i++) {

            String unSms = null;

            if(mesSms.get(i).getNumber().equals(number)) {
                unSms = "Numero => " + number + "\n" +
                        "Type => " + mesSms.get(i).getType() + "\n" +
                        "Message => " + mesSms.get(i).getBody() + "\n" +
                        "Date => " + mesSms.get(i).getDate() + "\n";

                arrayAdapterList.add(unSms);
            }
        }
        listConversation.post(new Runnable() {
            @Override
            public void run() {
                listConversation.smoothScrollToPosition(listConversation.getCount());
            }
        });
    }

On envoie donc le numéro de téléphone, ce qui nous permet de récupérer le contact ET les sms à afficher ainsi :

    public void AfficherConversation(String number) {

        for(int i = 0; i<mesSms.size(); i++) {

            String unSms = null;

            if(mesSms.get(i).getNumber().equals(number)) {
                unSms = "Numero => " + number + "\n" +
                        "Type => " + mesSms.get(i).getType() + "\n" +
                        "Message => " + mesSms.get(i).getBody() + "\n" +
                        "Date => " + mesSms.get(i).getDate() + "\n";

                arrayAdapterList.add(unSms);
            }
        }
        listConversation.post(new Runnable() {
            @Override
            public void run() {
                listConversation.smoothScrollToPosition(listConversation.getCount());
            }
        });
    }

Ce qui donne :

![](https://image.noelshack.com/fichiers/2017/21/1495782224-capture2.png)


