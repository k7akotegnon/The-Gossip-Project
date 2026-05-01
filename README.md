# The Gossip Project - BDD Relationnelle (S5J4)

## 📝 Présentation
C'est l'architecture la plus complexe de la semaine. Ce projet modélise un réseau social de potins complet incluant :
- Des relations N-N (Potins/Tags).
- Des commentaires et des likes.
- Un système de **Messages Privés** utilisant des alias (`class_name`) pour distinguer l'expéditeur du destinataire.

## 🚀 Installation
1. `bundle install`
2. `rails db:migrate`
3. `rails db:seed`

## 💎 Fonctionnalité Clé
L'association des messages privés est gérée manuellement pour pointer vers la table `Users` :
- `User.first.sent_messages`
- `User.first.received_messages`