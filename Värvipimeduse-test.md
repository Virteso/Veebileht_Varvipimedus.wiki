## Ülesehitus

Test on tehtud Ishihara testiga sarnaselt, ehk kasutatakse pilte, kus on erinevat värvi täppid.

Täpid asetsevad nii, et osadest neist moodustub mingi arv.

Seda arvu on näha, kuna see on moodustatud, ülejäänud pildil olevatest täppidest, teist värvi täppidega, kuid need värvid on valitud nii, et värvipimedal oleks neid raske eristada.

Sellepärast suudab tavalise nägemisega inimene pildilt numbri leida, kuid värvipime mitte.

Pärast arvu tuvastamist peab testitav selle sisestama või valima.

Siis kuvatakse järgmine pilt, ja nii saab mõne pildiga testides teada inimese värvipimedusest.

Lisaks sellele saab hea värvivalikuga testida ka kui süvenenud ja mis tüüpi värvipimedus on testitaval.

## Valiku põhjus

Selline testi tüüp sai valitud, kuna
* seda on võrdlemisi lihtne implementeerida
* see on ülemaailmselt tuntud ja tunnustatud
* see test on effektiivne nii värvipimeduse tüübi kui ka selle tugevuse kontrollimiseks

## Meie test

Hetkel on implementeeritud ainult rohe- ja punapimeduse test.

Testis kuvatakse järjest 12 varasemalt valitud pilti ja neli valikuvastust.

Sõltuvalt vastustest kuvatakse testi lõpus inimese õigesti valitud arvude kogus ja sellest saab järeldada värvipimeduse olemasolu ja tugevust.