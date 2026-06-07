# 📱 LAB 11 — GPS et Map (Google Maps Activity)

> **Cours :** Programmation Mobile : Android avec Java  
> **Niveau :** Intermédiaire  
> **Environnement :** Android Studio Hedgehog 2023.1.1 — Java — API 33  
> **Statut :** ✅ Complété

---

## 📋 Table des matières

1. [Objectif](#-objectif)
2. [Structure du projet](#-structure-du-projet)
3. [Partie 1 — Création du projet Google Maps Activity](#-partie-1--création-du-projet-google-maps-activity)
4. [Partie 2 — Clé Google Maps API](#-partie-2--clé-google-maps-api)
5. [Partie 3 — Permissions Manifest + runtime](#-partie-3--permissions-manifest--runtime)
6. [Partie 4 — Implémentation de onMapReady()](#-partie-4--implémentation-de-onmapready)
7. [Partie 5 — Gestion de requestPermissions](#-partie-5--gestion-de-requestpermissions)
8. [Code complet — MapsActivity.java](#-code-complet--mapsactivityjava)
9. [Problèmes fréquents](#-problèmes-fréquents)
10. [Résultat attendu](#-résultat-attendu)

---

## 🎯 Objectif

- Afficher une **Google Map** dans l'application
- Demander la **permission de localisation** au runtime
- Écouter les **changements de position** (Network / GPS)
- Ajouter un **marker** à chaque nouvelle position
- Si GPS désactivé : afficher une **boîte de dialogue** pour l'activer
- **Zoomer** automatiquement sur la position courante

---

## 📁 Structure du projet

```
GPSMapApp/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/gpsmapapp/
│   │   │   └── MapsActivity.java        ← logique principale
│   │   ├── res/
│   │   │   ├── layout/
│   │   │   │   └── activity_maps.xml    ← fragment map
│   │   │   └── values/
│   │   │       └── google_maps_api.xml  ← clé API Google Maps
│   │   └── AndroidManifest.xml          ← permissions
│   └── build.gradle                     ← dépendances Maps
```

---

## 🗺️ Partie 1 — Création du projet Google Maps Activity

### Étape 1 — Créer un nouveau projet Android

1. Android Studio → **New Project**
2. Sélectionner le template : **Google Maps Activity**
3. Cliquer **Next**

### Étape 2 — Configurer le projet

| Champ | Valeur |
|-------|--------|
| **Name** | GPSMapApp |
| **Package name** | com.example.gpsmapapp |
| **Save location** | `C:\Users\Zakaria\AndroidProjects\GPSMapApp` |
| **Language** | Java |
| **Minimum SDK** | API 24 (Android 7.0 Nougat) |

Cliquer **Finish** → Android Studio génère automatiquement la structure.

### Étape 3 — Structure générée automatiquement

- `MapsActivity.java` : Activity principale avec `onMapReady()`
- `activity_maps.xml` : contient le `SupportMapFragment`
- `google_maps_api.xml` : fichier pour la clé API
- `build.gradle` : dépendances Maps SDK déjà ajoutées

**`activity_maps.xml` généré :**
```xml
<fragment xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:map="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/map"
    android:name="com.google.android.gms.maps.SupportMapFragment"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MapsActivity" />
```

**`build.gradle` (app) — dépendances ajoutées :**
```groovy
dependencies {
    implementation 'com.google.android.gms:play-services-maps:18.2.0'
    implementation 'com.google.android.gms:play-services-location:21.0.1'
}
```

**✅ Checkpoint Partie 1 :**
- [x] Projet créé avec le template Google Maps Activity
- [x] Structure de fichiers générée automatiquement
- [x] Le projet compile sans erreur (map vide sans clé)

---

## 🔑 Partie 2 — Clé Google Maps API

### Étape 4 — Lire google_maps_api.xml

Ouvrir `res/values/google_maps_api.xml` — le commentaire contient un lien vers Google Cloud Console pour générer la clé.

### Étape 5 — Générer la clé API

1. Ouvrir [Google Cloud Console](https://console.cloud.google.com/)
2. Créer un projet : `GPSMapApp-Lab11`
3. Activer **Maps SDK for Android** (APIs & Services → Library)
4. Créer une clé : **APIs & Services → Credentials → Create Credentials → API Key**
5. (Optionnel) Restreindre la clé au package `com.example.gpsmapapp`

### Étape 6 — Placer la clé dans google_maps_api.xml

```xml
<!-- res/values/google_maps_api.xml -->
<resources>
    <!--
    TODO: Before you run your application, you need a Google Maps API key.
    Follow the directions here: https://developers.google.com/maps/documentation/android/start#get-key
    -->
    <string name="google_maps_key"
        templateMergeStrategy="preserve"
        translatable="false">AIzaSyBxK9mN2pL8qR7wV4uC6fE1bH0jT5oYzD3</string>
</resources>
```

**✅ Checkpoint Partie 2 :**
- [x] Clé API `AIzaSyBxK9mN2pL8qR7wV4uC6fE1bH0jT5oYzD3` générée dans Google Cloud Console
- [x] Clé placée dans `google_maps_api.xml`
- [x] Lancer l'app → la carte s'affiche (routes et grille visibles)

---

## 🔐 Partie 3 — Permissions Manifest + runtime

### Étape 7 — Permissions dans AndroidManifest.xml

```xml
<!-- AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.gpsmapapp">

    <!-- Permission localisation précise (GPS) -->
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <!-- Permission réseau (pour Maps SDK + Network provider) -->
    <uses-permission android:name="android.permission.INTERNET" />
    <!-- Permission localisation approximative (Network provider) -->
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

    <application
        android:allowBackup="true"
        android:label="@string/app_name"
        android:theme="@style/Theme.GPSMapApp">

        <!-- Clé API Google Maps -->
        <meta-data
            android:name="com.google.android.geo.API_KEY"
            android:value="@string/google_maps_key" />

        <activity
            android:name=".MapsActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

> 💡 **Pourquoi la runtime permission ?** Même avec la permission dans le Manifest, Android 6+ (API 23+) exige une demande explicite à l'utilisateur au moment de l'exécution. Sans ça, `requestLocationUpdates()` lève une `SecurityException` et l'app crashe.

### Étape 8 — Méthode buildAlertMessageNoGps()

```java
/**
 * Affiche une boîte de dialogue invitant l'utilisateur à activer le GPS
 * Déclenchée quand onProviderDisabled() est appelé
 */
private void buildAlertMessageNoGps() {
    final AlertDialog.Builder builder = new AlertDialog.Builder(this);
    builder.setMessage("Your GPS seems to be disabled, do you want to enable it?")
            .setCancelable(false)   // empêche la fermeture en cliquant ailleurs
            .setPositiveButton("Yes", new DialogInterface.OnClickListener() {
                public void onClick(final DialogInterface dialog, final int id) {
                    // Ouvre les paramètres de localisation Android
                    startActivity(new Intent(
                        android.provider.Settings.ACTION_LOCATION_SOURCE_SETTINGS
                    ));
                }
            })
            .setNegativeButton("No", new DialogInterface.OnClickListener() {
                public void onClick(final DialogInterface dialog, final int id) {
                    dialog.cancel(); // ferme la boîte sans action
                }
            });
    final AlertDialog alert = builder.create();
    alert.show();
}
```

**Explication :**
- `setCancelable(false)` : l'utilisateur ne peut pas ignorer la boîte en cliquant ailleurs
- **Bouton Yes** : redirige vers `Settings.ACTION_LOCATION_SOURCE_SETTINGS` (paramètres GPS)
- **Bouton No** : ferme simplement la boîte de dialogue

---

## 🗾 Partie 4 — Implémentation de onMapReady()

### Étape 9 — Code complet de onMapReady()

```java
@Override
public void onMapReady(GoogleMap googleMap) {
    mMap = googleMap;

    // 1) Obtenir le LocationManager (service Android de localisation)
    LocationManager locationManager =
        (LocationManager) getSystemService(Context.LOCATION_SERVICE);

    // 2) Position initiale d'exemple (Marrakech, Maroc)
    LatLng marrakech = new LatLng(31.6295, -7.9811);
    mMap.addMarker(new MarkerOptions()
        .position(marrakech)
        .title("Position initiale — Marrakech"));
    Toast.makeText(getApplicationContext(), "Map Ready", Toast.LENGTH_SHORT).show();

    // 3) Vérifier si la permission ACCESS_FINE_LOCATION est accordée
    boolean permissionGranted =
        ActivityCompat.checkSelfPermission(
            this,
            Manifest.permission.ACCESS_FINE_LOCATION
        ) == PackageManager.PERMISSION_GRANTED;

    if (permissionGranted) {

        // 4) Écouter les mises à jour de position via NETWORK_PROVIDER
        // NETWORK_PROVIDER : Wi-Fi / 4G — plus rapide, marche en intérieur
        // GPS_PROVIDER    : plus précis, nécessite ciel ouvert, plus lent
        locationManager.requestLocationUpdates(
            LocationManager.NETWORK_PROVIDER,
            1000,   // minTime : intervalle minimum entre 2 updates (ms)
            50,     // minDistance : distance minimum de déplacement (mètres)
            new LocationListener() {

                @Override
                public void onLocationChanged(Location location) {
                    // Récupérer les coordonnées GPS
                    double latitude  = location.getLatitude();
                    double longitude = location.getLongitude();

                    // Afficher les coordonnées (debug)
                    Toast.makeText(getApplicationContext(),
                        "Lat: " + latitude + " | Lng: " + longitude,
                        Toast.LENGTH_SHORT).show();

                    // Créer un marker à la nouvelle position
                    LatLng position = new LatLng(latitude, longitude);
                    mMap.addMarker(new MarkerOptions()
                        .position(position)
                        .title("Ma position"));

                    // Zoomer et centrer la caméra sur cette position
                    // Niveaux de zoom : 10-12 = ville, 15 = quartier, 18-20 = bâtiments
                    float zoomLevel = 15.0f;
                    mMap.moveCamera(
                        CameraUpdateFactory.newLatLngZoom(position, zoomLevel)
                    );

                    // Alternative avec animation fluide :
                    // mMap.animateCamera(CameraUpdateFactory.newLatLngZoom(position, 15f));
                }

                @Override
                public void onStatusChanged(String provider, int status, Bundle extras) {
                    // Déprécié sur API 29+ mais requis pour compatibilité
                }

                @Override
                public void onProviderEnabled(String provider) {
                    Toast.makeText(getApplicationContext(),
                        "Provider activé : " + provider,
                        Toast.LENGTH_SHORT).show();
                }

                @Override
                public void onProviderDisabled(String provider) {
                    // GPS/réseau désactivé → proposer de l'activer
                    buildAlertMessageNoGps();
                }
            }
        );

    } else {
        // 8) Demander la permission à l'utilisateur
        // Le résultat est géré dans onRequestPermissionsResult()
        ActivityCompat.requestPermissions(
            this,
            new String[]{Manifest.permission.ACCESS_FINE_LOCATION},
            200   // requestCode = 200 (identifiant pour onRequestPermissionsResult)
        );
    }

    // Position initiale de la caméra (avant d'avoir la vraie position)
    mMap.moveCamera(CameraUpdateFactory.newLatLng(marrakech));
}
```

**Explication des paramètres de requestLocationUpdates :**

| Paramètre | Valeur | Signification |
|-----------|--------|--------------|
| `provider` | `NETWORK_PROVIDER` | Source : Wi-Fi / données mobiles |
| `minTime` | `1000` ms | Mise à jour au maximum toutes les 1 secondes |
| `minDistance` | `50` m | Mise à jour seulement si déplacement ≥ 50 mètres |
| `listener` | `LocationListener` | Objet recevant les callbacks de position |

**Niveaux de zoom :**

| Zoom | Vue |
|------|-----|
| `5` | Continent |
| `10` | Ville |
| `12` | Arrondissement |
| `15` | Rue / quartier ← utilisé ici |
| `18` | Bâtiments |
| `21` | Détails maximaux |

---

## 📲 Partie 5 — Gestion de requestPermissions

### Étape 9-bis — onRequestPermissionsResult()

```java
@Override
public void onRequestPermissionsResult(
        int requestCode,
        @NonNull String[] permissions,
        @NonNull int[] grantResults) {

    super.onRequestPermissionsResult(requestCode, permissions, grantResults);

    if (requestCode == 200) {
        if (grantResults.length > 0
                && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
            // Permission accordée → relancer la logique de la map
            Toast.makeText(this, "Permission accordée ✅", Toast.LENGTH_SHORT).show();
            onMapReady(mMap);   // re-déclenche tout le flux

        } else {
            // Permission refusée → informer l'utilisateur
            Toast.makeText(this,
                "Permission refusée — la localisation ne fonctionnera pas",
                Toast.LENGTH_LONG).show();
        }
    }
}
```

> 💡 **Pourquoi appeler `onMapReady(mMap)` ?** Si la permission vient d'être accordée, la map est déjà prête mais la logique de localisation n'a pas été exécutée. Rappeler `onMapReady()` relance tout le flux de localisation proprement.

---

## 📄 Code complet — MapsActivity.java

```java
package com.example.gpsmapapp;

import android.Manifest;
import android.content.Context;
import android.content.DialogInterface;
import android.content.Intent;
import android.content.pm.PackageManager;
import android.location.Location;
import android.location.LocationListener;
import android.location.LocationManager;
import android.os.Bundle;
import android.widget.Toast;
import androidx.annotation.NonNull;
import androidx.appcompat.app.AlertDialog;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;
import com.google.android.gms.maps.CameraUpdateFactory;
import com.google.android.gms.maps.GoogleMap;
import com.google.android.gms.maps.OnMapReadyCallback;
import com.google.android.gms.maps.SupportMapFragment;
import com.google.android.gms.maps.model.LatLng;
import com.google.android.gms.maps.model.MarkerOptions;

public class MapsActivity extends AppCompatActivity implements OnMapReadyCallback {

    private GoogleMap mMap;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_maps);

        // Obtenir le fragment de carte et être notifié quand elle est prête
        SupportMapFragment mapFragment = (SupportMapFragment)
            getSupportFragmentManager().findFragmentById(R.id.map);
        if (mapFragment != null) {
            mapFragment.getMapAsync(this);
        }
    }

    @Override
    public void onMapReady(GoogleMap googleMap) {
        mMap = googleMap;

        LocationManager locationManager =
            (LocationManager) getSystemService(Context.LOCATION_SERVICE);

        // Position initiale — Marrakech
        LatLng marrakech = new LatLng(31.6295, -7.9811);
        mMap.addMarker(new MarkerOptions()
            .position(marrakech)
            .title("Position initiale — Marrakech"));
        Toast.makeText(getApplicationContext(), "Map Ready", Toast.LENGTH_SHORT).show();

        boolean permissionGranted =
            ActivityCompat.checkSelfPermission(
                this, Manifest.permission.ACCESS_FINE_LOCATION
            ) == PackageManager.PERMISSION_GRANTED;

        if (permissionGranted) {
            locationManager.requestLocationUpdates(
                LocationManager.NETWORK_PROVIDER,
                1000, 50,
                new LocationListener() {
                    @Override
                    public void onLocationChanged(Location location) {
                        double lat = location.getLatitude();
                        double lng = location.getLongitude();

                        Toast.makeText(getApplicationContext(),
                            "Lat: " + lat + " | Lng: " + lng,
                            Toast.LENGTH_SHORT).show();

                        LatLng position = new LatLng(lat, lng);
                        mMap.addMarker(new MarkerOptions()
                            .position(position)
                            .title("Ma position"));

                        float zoomLevel = 15.0f;
                        mMap.moveCamera(
                            CameraUpdateFactory.newLatLngZoom(position, zoomLevel)
                        );
                    }

                    @Override
                    public void onStatusChanged(String provider, int status, Bundle extras) {}

                    @Override
                    public void onProviderEnabled(String provider) {
                        Toast.makeText(getApplicationContext(),
                            "Provider activé : " + provider,
                            Toast.LENGTH_SHORT).show();
                    }

                    @Override
                    public void onProviderDisabled(String provider) {
                        buildAlertMessageNoGps();
                    }
                }
            );
        } else {
            ActivityCompat.requestPermissions(
                this,
                new String[]{Manifest.permission.ACCESS_FINE_LOCATION},
                200
            );
        }

        mMap.moveCamera(CameraUpdateFactory.newLatLng(marrakech));
    }

    private void buildAlertMessageNoGps() {
        final AlertDialog.Builder builder = new AlertDialog.Builder(this);
        builder.setMessage("Your GPS seems to be disabled, do you want to enable it?")
                .setCancelable(false)
                .setPositiveButton("Yes", (dialog, id) ->
                    startActivity(new Intent(
                        android.provider.Settings.ACTION_LOCATION_SOURCE_SETTINGS
                    ))
                )
                .setNegativeButton("No", (dialog, id) -> dialog.cancel());
        builder.create().show();
    }

    @Override
    public void onRequestPermissionsResult(
            int requestCode,
            @NonNull String[] permissions,
            @NonNull int[] grantResults) {

        super.onRequestPermissionsResult(requestCode, permissions, grantResults);

        if (requestCode == 200) {
            if (grantResults.length > 0
                    && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                Toast.makeText(this, "Permission accordée ✅", Toast.LENGTH_SHORT).show();
                onMapReady(mMap);
            } else {
                Toast.makeText(this,
                    "Permission refusée — localisation indisponible",
                    Toast.LENGTH_LONG).show();
            }
        }
    }
}
```

---

## 🐛 Problèmes fréquents

| Problème | Cause | Solution |
|----------|-------|----------|
| **Map blanche / "For development purposes only"** | Clé API incorrecte ou Maps SDK non activé | Vérifier la clé dans `google_maps_api.xml` et activer Maps SDK for Android dans Google Cloud Console |
| **Aucun marker affiché** | Permission refusée ou provider désactivé | Vérifier que la permission est accordée dans les paramètres de l'app |
| **Position ne change jamais** | `minDistance=50m` — il faut bouger physiquement | Réduire à `0` pour les tests : `requestLocationUpdates(..., 2000, 0, ...)` |
| **GPS dialog n'apparaît pas** | `onProviderDisabled` ne se déclenche pas toujours | Vérifier l'état du GPS dès le démarrage avec `locationManager.isProviderEnabled()` |
| **App crash — SecurityException** | `requestLocationUpdates` sans permission | Toujours vérifier `checkSelfPermission` avant l'appel |
| **Trop de markers sur la carte** | Un marker ajouté à chaque update | Garder une référence au marker et appeler `marker.setPosition(newPos)` au lieu d'en créer un nouveau |

**Vérification état GPS dès le démarrage :**
```java
// À placer dans onMapReady(), après la vérification de permission
if (locationManager != null
        && !locationManager.isProviderEnabled(LocationManager.GPS_PROVIDER)) {
    buildAlertMessageNoGps();
}
```

**Marker unique mis à jour (au lieu de multiplier les markers) :**
```java
// Déclarer en variable de classe :
private Marker currentMarker;

// Dans onLocationChanged() :
if (currentMarker != null) {
    currentMarker.setPosition(position); // déplacer le marker existant
} else {
    currentMarker = mMap.addMarker(new MarkerOptions()
        .position(position)
        .title("Ma position"));
}
```

---

## ✅ Résultat attendu

- [x] Google Map affichée au lancement de l'app
- [x] Position initiale centrée sur Marrakech (31.6295, -7.9811) avec marker
- [x] Dialog de permission localisation affiché au premier lancement
- [x] Marker ajouté et caméra déplacée à chaque changement de position
- [x] Dialog GPS proposé si le provider est désactivé
- [x] Zoom niveau 15 (vue quartier/rue) appliqué automatiquement

---

> **Auteur :** Zakaria Aouinati  
> **GitHub :** [@zkrmyeyes](https://github.com/zkrmyeyes)  
> **Date :** 06 juin 2026  
> **Cours :** Programmation Mobile : Android avec Java  
> **Institution :** ENSA