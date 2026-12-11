# capteurs<?php

// Récupérer le chemin demandé
$chemin = trim(parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH), '/');

// Tableau des capteurs (conservé comme à l'origine)
$capteurs = [
    ['id' => 1, 'nom' => 'Température salle S206', 'valeur' => 21.5, 'unite' => '°C', 'actif' => true],
    ['id' => 2, 'nom' => 'Humidité salle S206', 'valeur' => 48, 'unite' => '%', 'actif' => true],
    ['id' => 3, 'nom' => 'CO2 salle S206', 'valeur' => 820, 'unite' => 'ppm', 'actif' => false],
    ['id' => 4, 'nom' => 'Luminosité salle S206', 'valeur' => 350, 'unite' => 'lx', 'actif' => true],
];

// Laisser le serveur afficher les fichiers existants
if ($chemin === '' || is_file(__DIR__ . '/' . $chemin)) {
    return false;
}

// Définir le type de réponse
header('Content-Type: application/json; charset=utf-8');

// Fonction de réponse JSON
function repondre(int $code, array $donnees): void
{
    http_response_code($code);
    echo json_encode($donnees, JSON_UNESCAPED_UNICODE);
    exit;
}

// Découper le chemin
$morceaux = explode('/', $chemin);

// Vérifier la route principale
if ($morceaux[0] !== 'capteurs') {
    repondre(404, ['erreur' => 'Route inconnue']);
}

// Afficher tous les capteurs
if (count($morceaux) === 1) {
    repondre(200, $capteurs);
}

// Afficher un capteur selon son identifiant
if (count($morceaux) === 2 && ctype_digit($morceaux[1])) {

    $id = (int) $morceaux[1];

    foreach ($capteurs as $capteur) {
        if ($capteur['id'] === $id) {
            repondre(200, $capteur);
        }
    }

    repondre(404, ['erreur' => 'Capteur introuvable']);
}

// Route inconnue
repondre(404, ['erreur' => 'Route inconnue']);
