import webbrowser
import subprocess


def scanner_usb():
    appareils = []
    vus = set()
    try:
        result = subprocess.run(['wmic', 'path', 'Win32_PnPEntity', 'where', 'DeviceID like "%USB%"', 'get', 'Caption'],
                                capture_output=True, text=True, timeout=10, encoding='cp850', errors='ignore',
                                creationflags=subprocess.CREATE_NO_WINDOW)

        for ligne in result.stdout.split('\n')[1:]:
            ligne = ligne.strip()
            if ligne and ligne != "Caption" and ligne not in vus:
                vus.add(ligne)
                l = ligne.lower()

                if "keyboard" in l or "clavier" in l or "g213" in l:
                    t = "Clavier"
                elif "mouse" in l or "souris" in l:
                    t = "Souris"
                elif "hub" in l:
                    t = "Hub USB"
                elif "storage" in l or "disk" in l:
                    t = "Cle USB"
                elif "network" in l or "wifi" in l:
                    t = "Carte reseau"
                elif "audio" in l or "sound" in l:
                    t = "Audio"
                else:
                    t = ligne

                appareils.append({"type": t, "nom": ligne})
    except:
        pass
    return appareils


sessions = []

while True:
    print("\n=== BONJOUR ===\n")
    prenom = input("Prenom : ")
    nom = input("Nom : ")
    poste = input("Numero de poste : ")
    print(f"\nBonjour {prenom} {nom} - Poste {poste}\nScan USB...\n")
    appareils = scanner_usb()
    print(f"{len(appareils)} appareil(s)\n")
    sessions.append({"prenom": prenom, "nom": nom, "poste": poste, "appareils": appareils})
    if input("Continuer ? (oui/non) : ").lower() == "non": break

html = """<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>Rapport USB</title>
    <style>
        body {font-family: Arial; background: #667eea; padding: 20px;}
        .box {max-width: 900px; margin: 0 auto; background: white; border-radius: 15px; padding: 30px;}
        h1 {color: #667eea; text-align: center;}
        .session {border: 2px solid #667eea; padding: 20px; margin: 20px 0; border-radius: 10px;}
        .info {background: #f0f0f0; padding: 15px; border-radius: 5px; margin: 10px 0;}
        .total {background: #667eea; color: white; padding: 10px; border-radius: 5px; margin: 10px 0; font-weight: bold;}
        .appareil {background: #f9f9f9; padding: 12px; margin: 8px 0; border-left: 5px solid #28a745; border-radius: 4px;}
        .type {font-weight: bold; color: #667eea;}
    </style>
</head>
<body>
    <div class="box">
        <h1>Rapport USB</h1>
"""

for i, s in enumerate(sessions, 1):
    html += f"""
        <div class="session">
            <h2>Session {i}</h2>
            <div class="info">Bonjour {s['prenom']} {s['nom']} - Poste {s['poste']}</div>
            <div class="total">{len(s['appareils'])} appareil(s)</div>
"""
    for app in s['appareils']:
        html += f'<div class="appareil"><div class="type">{app["type"]}</div><div>{app["nom"]}</div></div>\n'
    html += "</div>\n"

html += "</div></body></html>"

with open("rapport.html", "w", encoding="utf-8") as f:
    f.write(html)

webbrowser.open("rapport.html")
