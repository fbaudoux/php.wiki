XAMPP est livré avec un outils d'administration de la base de données.

Pour y accéder, ouvrer un navigateur à l'adresse : 

http://localhost/phpmyadmin/

La page suivante s'affiche : 

<img width="1720" alt="image" src="https://github.com/user-attachments/assets/21168990-9028-4693-aa31-136daae2c889" />

Sur la partie gauche de l'ecran, il y a une arborescence 

<img width="265" alt="image" src="https://github.com/user-attachments/assets/46ac9c2b-4cf2-4f72-b98f-08e7c7d930e9" />

Cliquer sur le bouton "New"

Cela va nous permettre de créer un nouvelle base de données. Il nous est demandé de saisir un nom à cette base. Nous allons l'appeler isme.  
Entrer le nom isme et cliquer sur Create.

<img width="1332" alt="image" src="https://github.com/user-attachments/assets/10505946-9d39-4544-8e61-56907152fe37" />

Nous arrivons sur une page qui nous indique qu'il n'y a pas de tables dans notre base de données. C'est normal puisqu'on vient juste de la créer.  
Pour y remédier, nous allons sélectionner l'onglet SQL.

<img width="1340" alt="image" src="https://github.com/user-attachments/assets/a11cba1f-ad2c-4883-a030-271eb8fdaf17" />


Nous arrivons sur une page blanche et nous allons faire comme pour le TP sur le langage SQL, copier coller le script qui se trouve juste après cette prise d'écran.

<img width="1315" alt="image" src="https://github.com/user-attachments/assets/197074a5-6b62-4c85-a896-23dc6c2269e1" />

```
-- Création de la table client
CREATE TABLE client (
    numero_client INT PRIMARY KEY,
    nom VARCHAR(100) NOT NULL,
    prenom VARCHAR(100) NOT NULL,
    adresse_mail VARCHAR(100) NOT NULL,
    date_naissance DATE
);

-- Création de la table campagne
CREATE TABLE campagne (
    numero_campagne INT PRIMARY KEY,
    titre VARCHAR(255) NOT NULL
);

-- Création de la table commande
CREATE TABLE commande (
    numero_commande INT PRIMARY KEY,
    date_commande DATE NOT NULL,
    prix DECIMAL(10, 2) NOT NULL,
    titre_commande VARCHAR(255) NOT NULL,
    reference_client INT,
    reference_campagne INT,
    FOREIGN KEY (reference_client) REFERENCES client(numero_client),
    FOREIGN KEY (reference_campagne) REFERENCES campagne(numero_campagne)
);

INSERT INTO client (numero_client, nom, prenom, adresse_mail, date_naissance) VALUES
(1, 'Dupont', 'Jean', 'jean.dupont@example.com', '1980-05-15'),
(2, 'Martin', 'Marie', 'marie.martin@example.com', '1985-07-20'),
(3, 'Durand', 'Paul', 'paul.durand@example.com', '1990-03-10'),
(4, 'Lefevre', 'Sophie', 'sophie.lefevre@example.com', '1975-11-30'),
(5, 'Roux', 'Pierre', 'pierre.roux@example.com', '1982-09-05'),
(6, 'Moreau', 'Claire', 'claire.moreau@example.com', '1995-02-12'),
(7, 'Garnier', 'Luc', 'luc.garnier@example.com', '1978-06-25'),
(8, 'Chevalier', 'Anne', 'anne.chevalier@example.com', '1987-12-08'),
(9, 'Lambert', 'Marc', 'marc.lambert@example.com', '1992-04-18'),
(10, 'Faure', 'Julie', 'julie.faure@example.com', '1983-08-22'),
(11, 'Brun', 'Thomas', 'thomas.brun@example.com', '1979-10-30'),
(12, 'Gauthier', 'Emilie', 'emilie.gauthier@example.com', '1989-01-15'),
(13, 'Robin', 'David', 'david.robin@example.com', '1991-05-28'),
(14, 'Clement', 'Sandra', 'sandra.clement@example.com', '1984-09-03'),
(15, 'Morin', 'Eric', 'eric.morin@example.com', '1981-11-17'),
(16, 'Simon', 'Laura', 'laura.simon@example.com', '1993-07-07'),
(17, 'Renard', 'Vincent', 'vincent.renard@example.com', '1977-02-27'),
(18, 'Leroy', 'Helene', 'helene.leroy@example.com', '1986-04-05'),
(19, 'Henry', 'Olivier', 'olivier.henry@example.com', '1994-06-12'),
(20, 'Roussel', 'Nathalie', 'nathalie.roussel@example.com', '1988-12-29'),
(21, 'Blanc', 'Fabien', 'fabien.blanc@example.com', '1976-03-19'),
(22, 'Boyer', 'Catherine', 'catherine.boyer@example.com', '1990-05-05'),
(23, 'Girard', 'Sebastien', 'sebastien.girard@example.com', '1982-08-14'),
(24, 'Dumont', 'Isabelle', 'isabelle.dumont@example.com', '1987-10-23'),
(25, 'Lemaire', 'Guillaume', 'guillaume.lemaire@example.com', '1991-01-09'),
(26, 'Muller', 'Caroline', 'caroline.muller@example.com', '1985-04-16'),
(27, 'Joly', 'Antoine', 'antoine.joly@example.com', '1978-06-04'),
(28, 'Mathieu', 'Valerie', 'valerie.mathieu@example.com', '1989-09-21'),
(29, 'Mercier', 'Benoit', 'benoit.mercier@example.com', '1993-03-11'),
(30, 'Guerin', 'Aurélie', 'aurelie.guerin@example.com', '1980-07-25'),
(31, 'Bernard', 'Jerome', 'jerome.bernard@example.com', '1984-11-08'),
(32, 'Rousseau', 'Sylvie', 'sylvie.rousseau@example.com', '1992-05-19'),
(33, 'Dufour', 'Nicolas', 'nicolas.dufour@example.com', '1986-09-29'),
(34, 'Bonnet', 'Christine', 'christine.bonnet@example.com', '1979-02-13'),
(35, 'Fournier', 'Francois', 'francois.fournier@example.com', '1983-06-06'),
(36, 'Giraud', 'Sophie', 'sophie.giraud@example.com', '1990-10-24'),
(37, 'Bertrand', 'Philippe', 'philippe.bertrand@example.com', '1988-04-02'),
(38, 'Barbier', 'Marie', 'marie.barbier@example.com', '1981-12-15'),
(39, 'Schmitt', 'Laurent', 'laurent.schmitt@example.com', '1994-08-26'),
(40, 'Meyer', 'Celine', 'celine.meyer@example.com', '1985-03-07'),
(41, 'Andre', 'Patrick', 'patrick.andre@example.com', '1977-05-22'),
(42, 'Leroux', 'Sandrine', 'sandrine.leroux@example.com', '1989-09-10'),
(43, 'Michaud', 'Yves', 'yves.michaud@example.com', '1991-01-18'),
(44, 'Legrand', 'Nadine', 'nadine.legrand@example.com', '1982-07-30'),
(45, 'Perrot', 'Xavier', 'xavier.perrot@example.com', '1987-11-05'),
(46, 'Bouvier', 'Veronique', 'veronique.bouvier@example.com', '1993-03-28'),
(47, 'Leclerc', 'Remy', 'remy.leclerc@example.com', '1979-06-14'),
(48, 'Pelletier', 'Brigitte', 'brigitte.pelletier@example.com', '1984-10-02'),
(49, 'Lecomte', 'Stephane', 'stephane.lecomte@example.com', '1990-02-20'),
(50, 'Renaud', 'Amelie', 'amelie.renaud@example.com', '1986-04-09');


INSERT INTO campagne (numero_campagne, titre) VALUES
(1, 'Campagne de Noël'),
(2, 'Soldes été'),
(3, 'Promotion de rentrée'),
(4, 'Offre spéciale Saint-Valentin'),
(5, 'Black Friday');

INSERT INTO commande (numero_commande, date_commande, prix, titre_commande, reference_client, reference_campagne) VALUES
(1, '2022-01-01', 150.50, 'Aspirateur', 1, 1),
(2, '2022-01-02', 200.00, 'Machine à laver', 2, 1),
(3, '2022-01-03', 300.75, 'Réfrigérateur', 3, 1),
(4, '2022-01-04', 400.00, 'Four', 4, 1),
(5, '2022-01-05', 50.00, 'Grille-pain', 5, 1),
(6, '2022-01-06', 100.25, 'Micro-ondes', 6, 1),
(7, '2022-01-07', 250.00, 'Lave-vaisselle', 7, 1),
(8, '2022-01-08', 350.50, 'Congélateur', 8, 1),
(9, '2022-01-09', 450.00, 'Sèche-linge', 9, 1),
(10, '2022-01-10', 75.00, 'Fer à repasser', 10, 1),
(11, '2022-01-11', 125.00, 'Cafetière', 11, 1),
(12, '2022-01-12', 175.00, 'Bouilloire', 12, 1),
(13, '2022-01-13', 225.00, 'Mixeur', 13, 1),
(14, '2022-01-14', 275.00, 'Blender', 14, 1),
(15, '2022-01-15', 325.00, 'Robot de cuisine', 15, 1),
(16, '2022-01-16', 375.00, 'Extracteur de jus', 16, 1),
(17, '2022-01-17', 425.00, 'Friteuse', 17, 1),
(18, '2022-01-18', 475.00, 'Cuisinière', 18, 1),
(19, '2022-01-19', 500.00, 'Hotte aspirante', 19, 1),
(20, '2022-01-20', 90.00, 'Aspirateur', 20, 1),
(21, '2022-01-21', 140.00, 'Machine à laver', 21, 1),
(22, '2022-01-22', 190.00, 'Réfrigérateur', 22, 1),
(23, '2022-01-23', 240.00, 'Four', 23, 1),
(24, '2022-01-24', 290.00, 'Grille-pain', 24, 1),
(25, '2022-01-25', 340.00, 'Micro-ondes', 25, 1),
(26, '2022-01-26', 390.00, 'Lave-vaisselle', 26, 1),
(27, '2022-01-27', 440.00, 'Congélateur', 27, 1),
(28, '2022-01-28', 490.00, 'Sèche-linge', 28, 1),
(29, '2022-01-29', 50.00, 'Fer à repasser', 29, 1),
(30, '2022-01-30', 100.00, 'Cafetière', 30, 1),
(31, '2022-01-31', 150.00, 'Bouilloire', 31, 1),
(32, '2022-02-01', 200.00, 'Mixeur', 32, 1),
(33, '2022-02-02', 250.00, 'Blender', 33, 1),
(34, '2022-02-03', 300.00, 'Robot de cuisine', 34, 1),
(35, '2022-02-04', 350.00, 'Extracteur de jus', 35, 1),
(36, '2022-02-05', 400.00, 'Friteuse', 36, 1),
(37, '2022-02-06', 450.00, 'Cuisinière', 37, 1),
(38, '2022-02-07', 500.00, 'Hotte aspirante', 38, 1),
(39, '2022-02-08', 75.00, 'Aspirateur', 39, 1),
(40, '2022-02-09', 125.00, 'Machine à laver', 40, 1),
(41, '2022-02-10', 175.00, 'Réfrigérateur', 41, 1),
(42, '2022-02-11', 225.00, 'Four', 42, 1),
(43, '2022-02-12', 275.00, 'Grille-pain', 43, 1),
(44, '2022-02-13', 325.00, 'Micro-ondes', 44, 1),
(45, '2022-02-14', 375.00, 'Lave-vaisselle', 45, 1),
(46, '2022-02-15', 425.00, 'Congélateur', 46, 1),
(47, '2022-02-16', 475.00, 'Sèche-linge', 47, 1),
(48, '2022-02-17', 50.00, 'Fer à repasser', 48, 1),
(49, '2022-02-18', 100.00, 'Cafetière', 49, 1),
(50, '2022-02-19', 150.00, 'Bouilloire', 50, 1),
(51, '2022-02-20', 200.00, 'Mixeur', 1, 2),
(52, '2022-02-21', 250.00, 'Blender', 2, 2),
(53, '2022-02-22', 300.00, 'Robot de cuisine', 3, 2),
(54, '2022-02-23', 350.00, 'Extracteur de jus', 4, 2),
(55, '2022-02-24', 400.00, 'Friteuse', 5, 2),
(56, '2022-02-25', 450.00, 'Cuisinière', 6, 2),
(57, '2022-02-26', 500.00, 'Hotte aspirante', 7, 2),
(58, '2022-02-27', 75.00, 'Aspirateur', 8, 2),
(59, '2022-02-28', 125.00, 'Machine à laver', 9, 2),
(60, '2022-03-01', 175.00, 'Réfrigérateur', 10, 2),
(61, '2022-03-02', 225.00, 'Four', 11, 2),
(62, '2022-03-03', 275.00, 'Grille-pain', 12, 2),
(63, '2022-03-04', 325.00, 'Micro-ondes', 13, 2),
(64, '2022-03-05', 375.00, 'Lave-vaisselle', 14, 2),
(65, '2022-03-06', 425.00, 'Congélateur', 15, 2),
(66, '2022-03-07', 475.00, 'Sèche-linge', 16, 2),
(67, '2022-03-08', 50.00, 'Fer à repasser', 17, 2),
(68, '2022-03-09', 100.00, 'Cafetière', 18, 2),
(69, '2022-03-10', 150.00, 'Bouilloire', 19, 2),
(70, '2022-03-11', 200.00, 'Mixeur', 20, 2),
(71, '2022-03-12', 250.00, 'Blender', 21, 2),
(72, '2022-03-13', 300.00, 'Robot de cuisine', 22, 2),
(73, '2022-03-14', 350.00, 'Extracteur de jus', 23, 2),
(74, '2022-03-15', 400.00, 'Friteuse', 24, 2),
(75, '2022-03-16', 450.00, 'Cuisinière', 25, 2),
(76, '2022-03-17', 500.00, 'Hotte aspirante', 26, 2),
(77, '2022-03-18', 75.00, 'Aspirateur', 27, 2),
(78, '2022-03-19', 125.00, 'Machine à laver', 28, 2),
(79, '2022-03-20', 175.00, 'Réfrigérateur', 29, 2),
(80, '2022-03-21', 225.00, 'Four', 30, 2),
(81, '2022-03-22', 275.00, 'Grille-pain', 31, 2),
(82, '2022-03-23', 325.00, 'Micro-ondes', 32, 2),
(83, '2022-03-24', 375.00, 'Lave-vaisselle', 33, 2),
(84, '2022-03-25', 425.00, 'Congélateur', 34, 2),
(85, '2022-03-26', 475.00, 'Sèche-linge', 35, 2),
(86, '2022-03-27', 50.00, 'Fer à repasser', 36, 2),
(87, '2022-03-28', 100.00, 'Cafetière', 37, 2),
(88, '2022-03-29', 150.00, 'Bouilloire', 38, 2),
(89, '2022-03-30', 200.00, 'Mixeur', 39, 2),
(90, '2022-03-31', 250.00, 'Blender', 40, 2),
(91, '2022-04-01', 300.00, 'Robot de cuisine', 41, 2),
(92, '2022-04-02', 350.00, 'Extracteur de jus', 42, 2),
(93, '2022-04-03', 400.00, 'Friteuse', 43, 2),
(94, '2022-04-04', 450.00, 'Cuisinière', 44, 2),
(95, '2022-04-05', 500.00, 'Hotte aspirante', 45, 2),
(96, '2022-04-06', 75.00, 'Aspirateur', 46, 2),
(97, '2022-04-07', 125.00, 'Machine à laver', 47, 2),
(98, '2022-04-08', 175.00, 'Réfrigérateur', 48, 2),
(99, '2022-04-09', 225.00, 'Four', 49, 2),
(100, '2022-04-10', 275.00, 'Grille-pain', 50, 2),
(101, '2022-04-11', 325.00, 'Micro-ondes', 1, 3),
(102, '2022-04-12', 375.00, 'Lave-vaisselle', 2, 3),
(103, '2022-04-13', 425.00, 'Congélateur', 3, 3),
(104, '2022-04-14', 475.00, 'Sèche-linge', 4, 3),
(105, '2022-04-15', 50.00, 'Fer à repasser', 5, 3),
(106, '2022-04-16', 100.00, 'Cafetière', 6, 3),
(107, '2022-04-17', 150.00, 'Bouilloire', 7, 3),
(108, '2022-04-18', 200.00, 'Mixeur', 8, 3),
(109, '2022-04-19', 250.00, 'Blender', 9, 3),
(110, '2022-04-20', 300.00, 'Robot de cuisine', 10, 3),
(111, '2022-04-21', 350.00, 'Extracteur de jus', 11, 3),
(112, '2022-04-22', 400.00, 'Friteuse', 12, 3),
(113, '2022-04-23', 450.00, 'Cuisinière', 13, 3),
(114, '2022-04-24', 500.00, 'Hotte aspirante', 14, 3),
(115, '2022-04-25', 75.00, 'Aspirateur', 15, 3),
(116, '2022-04-26', 125.00, 'Machine à laver', 16, 3),
(117, '2022-04-27', 175.00, 'Réfrigérateur', 17, 3),
(118, '2022-04-28', 225.00, 'Four', 18, 3),
(119, '2022-04-29', 275.00, 'Grille-pain', 19, 3),
(120, '2022-04-30', 325.00, 'Micro-ondes', 20, 3),
(121, '2022-05-01', 375.00, 'Lave-vaisselle', 21, 3),
(122, '2022-05-02', 425.00, 'Congélateur', 22, 3),
(123, '2022-05-03', 475.00, 'Sèche-linge', 23, 3),
(124, '2022-05-04', 50.00, 'Fer à repasser', 24, 3),
(125, '2022-05-05', 100.00, 'Cafetière', 25, 3),
(126, '2022-05-06', 150.00, 'Bouilloire', 26, 3),
(127, '2022-05-07', 200.00, 'Mixeur', 27, 3),
(128, '2022-05-08', 250.00, 'Blender', 28, 3),
(129, '2022-05-09', 300.00, 'Robot de cuisine', 29, 3),
(130, '2022-05-10', 350.00, 'Extracteur de jus', 30, 3),
(131, '2022-05-11', 400.00, 'Friteuse', 31, 3),
(132, '2022-05-12', 450.00, 'Cuisinière', 32, 3),
(133, '2022-05-13', 500.00, 'Hotte aspirante', 33, 3),
(134, '2022-05-14', 75.00, 'Aspirateur', 34, 3),
(135, '2022-05-15', 125.00, 'Machine à laver', 35, 3),
(136, '2022-05-16', 175.00, 'Réfrigérateur', 36, 3),
(137, '2022-05-17', 225.00, 'Four', 37, 3),
(138, '2022-05-18', 275.00, 'Grille-pain', 38, 3),
(139, '2022-05-19', 325.00, 'Micro-ondes', 39, 3),
(140, '2022-05-20', 375.00, 'Lave-vaisselle', 40, 3),
(141, '2022-05-21', 425.00, 'Congélateur', 41, 3),
(142, '2022-05-22', 475.00, 'Sèche-linge', 42, 3),
(143, '2022-05-23', 50.00, 'Fer à repasser', 43, 3),
(144, '2022-05-24', 100.00, 'Cafetière', 44, 3),
(145, '2022-05-25', 150.00, 'Bouilloire', 45, 3),
(146, '2022-05-26', 200.00, 'Mixeur', 46, 3),
(147, '2022-05-27', 250.00, 'Blender', 47, 3),
(148, '2022-05-28', 300.00, 'Robot de cuisine', 48, 3),
(149, '2022-05-29', 350.00, 'Extracteur de jus', 49, 3),
(150, '2022-05-30', 400.00, 'Friteuse', 50, 3),
(151, '2022-05-31', 450.00, 'Cuisinière', 1, 4),
(152, '2022-06-01', 500.00, 'Hotte aspirante', 2, 4),
(153, '2022-06-02', 75.00, 'Aspirateur', 3, 4),
(154, '2022-06-03', 125.00, 'Machine à laver', 4, 4),
(155, '2022-06-04', 175.00, 'Réfrigérateur', 5, 4),
(156, '2022-06-05', 225.00, 'Four', 6, 4),
(157, '2022-06-06', 275.00, 'Grille-pain', 7, 4),
(158, '2022-06-07', 325.00, 'Micro-ondes', 8, 4),
(159, '2022-06-08', 375.00, 'Lave-vaisselle', 9, 4),
(160, '2022-06-09', 425.00, 'Congélateur', 10, 4),
(161, '2022-06-10', 475.00, 'Sèche-linge', 11, 4),
(162, '2022-06-11', 50.00, 'Fer à repasser', 12, 4),
(163, '2022-06-12', 100.00, 'Cafetière', 13, 4),
(164, '2022-06-13', 150.00, 'Bouilloire', 14, 4),
(165, '2022-06-14', 200.00, 'Mixeur', 15, 4),
(166, '2022-06-15', 250.00, 'Blender', 16, 4),
(167, '2022-06-16', 300.00, 'Robot de cuisine', 17, 4),
(168, '2022-06-17', 350.00, 'Extracteur de jus', 18, 4),
(169, '2022-06-18', 400.00, 'Friteuse', 19, 4),
(170, '2022-06-19', 450.00, 'Cuisinière', 20, 4),
(171, '2022-06-20', 500.00, 'Hotte aspirante', 21, 4),
(172, '2022-06-21', 75.00, 'Aspirateur', 22, 4),
(173, '2022-06-22', 125.00, 'Machine à laver', 23, 4),
(174, '2022-06-23', 175.00, 'Réfrigérateur', 24, 4),
(175, '2022-06-24', 225.00, 'Four', 25, 4),
(176, '2022-06-25', 275.00, 'Grille-pain', 26, 4),
(177, '2022-06-26', 325.00, 'Micro-ondes', 27, 4),
(178, '2022-06-27', 375.00, 'Lave-vaisselle', 28, 4),
(179, '2022-06-28', 425.00, 'Congélateur', 29, 4),
(180, '2022-06-29', 475.00, 'Sèche-linge', 30, 4),
(181, '2022-06-30', 50.00, 'Fer à repasser', 31, 4),
(182, '2022-07-01', 100.00, 'Cafetière', 32, 4),
(183, '2022-07-02', 150.00, 'Bouilloire', 33, 4),
(184, '2022-07-03', 200.00, 'Mixeur', 34, 4),
(185, '2022-07-04', 250.00, 'Blender', 35, 4),
(186, '2022-07-05', 300.00, 'Robot de cuisine', 36, 4),
(187, '2022-07-06', 350.00, 'Extracteur de jus', 37, 4),
(188, '2022-07-07', 400.00, 'Friteuse', 38, 4),
(189, '2022-07-08', 450.00, 'Cuisinière', 39, 4),
(190, '2022-07-09', 500.00, 'Hotte aspirante', 40, 4),
(191, '2022-07-10', 75.00, 'Aspirateur', 41, 4),
(192, '2022-07-11', 125.00, 'Machine à laver', 42, 4),
(193, '2022-07-12', 175.00, 'Réfrigérateur', 43, 4),
(194, '2022-07-13', 225.00, 'Four', 44, 4),
(195, '2022-07-14', 275.00, 'Grille-pain', 45, 4),
(196, '2022-07-15', 325.00, 'Micro-ondes', 46, 4),
(197, '2022-07-16', 375.00, 'Lave-vaisselle', 47, 4),
(198, '2022-07-17', 425.00, 'Congélateur', 48, 4),
(199, '2022-07-18', 475.00, 'Sèche-linge', 49, 4),
(200, '2022-07-19', 50.00, 'Fer à repasser', 50, 4);

```

Pour exécuter ce script, il faut appuyer sur le bouton "Go" qui se situe tout en bas de la page ( cf prise d'ecran ci joint ) 

<img width="763" alt="image" src="https://github.com/user-attachments/assets/67974ffe-b812-4962-a2f7-6ecc0f4af4d9" />

Un grand nombre d'ordres SQL pour créer les tables et les remplir sont alors exécutés. Ils doivent tous être en vert et on ne va pas tous les vérifier un par un. Nous allons sélectionner l'onglet structure.


<img width="1319" alt="image" src="https://github.com/user-attachments/assets/c95d5280-635f-4e22-9ee2-99c90183a9c3" />

On constate que notre base dispose désormais de 3 tables que l'on connait bien :  
* campagne
* client
* commande

<img width="1370" alt="image" src="https://github.com/user-attachments/assets/98076173-69be-41d8-80c5-a59312796170" />

Nous sommes prêts pour la suite.

