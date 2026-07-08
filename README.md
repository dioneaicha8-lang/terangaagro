import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';

void main() {
runApp(const TerangaAgroApp());
}

class TerangaAgroApp extends StatelessWidget {
const TerangaAgroApp({super.key});

@override
Widget build(BuildContext context) {
return MaterialApp(
title: 'TerangaAgro',
debugShowCheckedModeBanner: false,
theme: ThemeData(
primarySwatch: Colors.green,
useMaterial3: true,
fontFamily: 'Roboto',
),
home: const DemarrageScreen(),
);
}
}

// =========================================================================
// MODELE : Utilisateur + Rôle
// =========================================================================

enum RoleUtilisateur { producteur, acheteur, transporteur }

extension RoleUtilisateurExtension on RoleUtilisateur {
String get libelle {
switch (this) {
case RoleUtilisateur.producteur:
return 'Producteur';
case RoleUtilisateur.acheteur:
return 'Acheteur';
case RoleUtilisateur.transporteur:
return 'Transporteur';
}
}

String get valeur => toString().split('.').last;

static RoleUtilisateur fromValeur(String valeur) {
return RoleUtilisateur.values.firstWhere(
(r) => r.valeur == valeur,
orElse: () => RoleUtilisateur.acheteur,
);
}
}

class Utilisateur {
final String id;
final String nom;
final String telephone;
final String localisation;
final RoleUtilisateur role;
final String motDePasse;

Utilisateur({
required this.id,
required this.nom,
required this.telephone,
required this.localisation,
required this.role,
required this.motDePasse,
});

Map<String, dynamic> toJson() => {
'id': id,
'nom': nom,
'telephone': telephone,
'localisation': localisation,
'role': role.valeur,
'motDePasse': motDePasse,
};

factory Utilisateur.fromJson(Map<String, dynamic> json) => Utilisateur(
id: json['id'],
nom: json['nom'],
telephone: json['telephone'],
localisation: json['localisation'],
role: RoleUtilisateurExtension.fromValeur(json['role']),
motDePasse: json['motDePasse'],
);
}

// =========================================================================
// SERVICE : Authentification (stockage local via SharedPreferences)
// =========================================================================

class AuthService {
static const _cleUtilisateurs = 'utilisateurs';
static const _cleUtilisateurConnecte = 'utilisateur_connecte_id';

Future<List<Utilisateur>> _getUtilisateurs() async {
final prefs = await SharedPreferences.getInstance();
final data = prefs.getString(_cleUtilisateurs);
if (data == null) return [];
final List liste = jsonDecode(data);
return liste.map((e) => Utilisateur.fromJson(e)).toList();
}

Future<void> _sauvegarderUtilisateurs(List<Utilisateur> utilisateurs) async {
final prefs = await SharedPreferences.getInstance();
final data = jsonEncode(utilisateurs.map((u) => u.toJson()).toList());
await prefs.setString(_cleUtilisateurs, data);
}

Future<String?> inscrire({
required String nom,
required String telephone,
required String localisation,
required RoleUtilisateur role,
required String motDePasse,
}) async {
final utilisateurs = await _getUtilisateurs();

    final dejaExistant = utilisateurs.any((u) => u.telephone == telephone);
    if (dejaExistant) {
      return 'Un compte existe déjà avec ce numéro de téléphone.';
    }

    final nouvel = Utilisateur(
      id: DateTime.now().millisecondsSinceEpoch.toString(),
      nom: nom,
      telephone: telephone,
      localisation: localisation,
      role: role,
      motDePasse: motDePasse,
    );

    utilisateurs.add(nouvel);
    await _sauvegarderUtilisateurs(utilisateurs);
    await _definirUtilisateurConnecte(nouvel.id);
    return null;
}

Future<String?> connecter({
required String telephone,
required String motDePasse,
}) async {
final utilisateurs = await _getUtilisateurs();

    Utilisateur? trouve;
    for (final u in utilisateurs) {
      if (u.telephone == telephone) {
        trouve = u;
        break;
      }
    }

    if (trouve == null) {
      return 'Aucun compte trouvé avec ce numéro de téléphone.';
    }
    if (trouve.motDePasse != motDePasse) {
      return 'Mot de passe incorrect.';
    }

    await _definirUtilisateurConnecte(trouve.id);
    return null;
}

Future<void> _definirUtilisateurConnecte(String id) async {
final prefs = await SharedPreferences.getInstance();
await prefs.setString(_cleUtilisateurConnecte, id);
}

Future<Utilisateur?> getUtilisateurConnecte() async {
final prefs = await SharedPreferences.getInstance();
final id = prefs.getString(_cleUtilisateurConnecte);
if (id == null) return null;

    final utilisateurs = await _getUtilisateurs();
    try {
      return utilisateurs.firstWhere((u) => u.id == id);
    } catch (_) {
      return null;
    }
}

Future<void> deconnecter() async {
final prefs = await SharedPreferences.getInstance();
await prefs.remove(_cleUtilisateurConnecte);
}
}

// =========================================================================
// ECRAN : Démarrage (vérifie si un utilisateur est déjà connecté)
// =========================================================================

class DemarrageScreen extends StatefulWidget {
const DemarrageScreen({super.key});

@override
State<DemarrageScreen> createState() => _DemarrageScreenState();
}

class _DemarrageScreenState extends State<DemarrageScreen> {
final _authService = AuthService();

@override
void initState() {
super.initState();
_verifierSession();
}

Future<void> _verifierSession() async {
final utilisateur = await _authService.getUtilisateurConnecte();
if (!mounted) return;

    Navigator.of(context).pushReplacement(
      MaterialPageRoute(
        builder: (_) =>
            utilisateur != null ? const AccueilScreen() : const ConnexionScreen(),
      ),
    );
}

@override
Widget build(BuildContext context) {
return const Scaffold(
body: Center(child: CircularProgressIndicator()),
);
}
}

// =========================================================================
// ECRAN : Connexion
// =========================================================================

class ConnexionScreen extends StatefulWidget {
const ConnexionScreen({super.key});

@override
State<ConnexionScreen> createState() => _ConnexionScreenState();
}

class _ConnexionScreenState extends State<ConnexionScreen> {
final _formKey = GlobalKey<FormState>();
final _telephoneController = TextEditingController();
final _motDePasseController = TextEditingController();
final _authService = AuthService();

bool _chargement = false;
bool _motDePasseVisible = false;
String? _erreur;

@override
void dispose() {
_telephoneController.dispose();
_motDePasseController.dispose();
super.dispose();
}

Future<void> _seConnecter() async {
if (!_formKey.currentState!.validate()) return;

    setState(() {
      _chargement = true;
      _erreur = null;
    });

    final erreur = await _authService.connecter(
      telephone: _telephoneController.text.trim(),
      motDePasse: _motDePasseController.text,
    );

    if (!mounted) return;
    setState(() => _chargement = false);

    if (erreur != null) {
      setState(() => _erreur = erreur);
    } else {
      Navigator.of(context).pushReplacement(
        MaterialPageRoute(builder: (_) => const AccueilScreen()),
      );
    }
}

@override
Widget build(BuildContext context) {
final vert = const Color(0xFF2E7D32);

    return Scaffold(
      backgroundColor: Colors.white,
      body: SafeArea(
        child: Center(
          child: SingleChildScrollView(
            padding: const EdgeInsets.symmetric(horizontal: 24),
            child: Form(
              key: _formKey,
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.stretch,
                children: [
                  const SizedBox(height: 40),
                  Icon(Icons.eco, size: 72, color: vert),
                  const SizedBox(height: 12),
                  Text(
                    'TerangaAgro',
                    textAlign: TextAlign.center,
                    style: TextStyle(
                      fontSize: 28,
                      fontWeight: FontWeight.bold,
                      color: vert,
                    ),
                  ),
                  const SizedBox(height: 4),
                  const Text(
                    'Connectez-vous à votre compte',
                    textAlign: TextAlign.center,
                    style: TextStyle(color: Colors.grey),
                  ),
                  const SizedBox(height: 32),
                  TextFormField(
                    controller: _telephoneController,
                    keyboardType: TextInputType.phone,
                    decoration: const InputDecoration(
                      labelText: 'Numéro de téléphone',
                      hintText: 'Ex : 77 123 45 67',
                      prefixIcon: Icon(Icons.phone),
                      border: OutlineInputBorder(),
                    ),
                    validator: (v) {
                      if (v == null || v.trim().isEmpty) {
                        return 'Veuillez entrer votre numéro de téléphone';
                      }
                      return null;
                    },
                  ),
                  const SizedBox(height: 16),
                  TextFormField(
                    controller: _motDePasseController,
                    obscureText: !_motDePasseVisible,
                    decoration: InputDecoration(
                      labelText: 'Mot de passe',
                      prefixIcon: const Icon(Icons.lock_outline),
                      suffixIcon: IconButton(
                        icon: Icon(_motDePasseVisible
                            ? Icons.visibility_off
                            : Icons.visibility),
                        onPressed: () => setState(
                            () => _motDePasseVisible = !_motDePasseVisible),
                      ),
                      border: const OutlineInputBorder(),
                    ),
                    validator: (v) {
                      if (v == null || v.isEmpty) {
                        return 'Veuillez entrer votre mot de passe';
                      }
                      return null;
                    },
                  ),
                  if (_erreur != null) ...[
                    const SizedBox(height: 12),
                    Text(
                      _erreur!,
                      style: const TextStyle(color: Colors.red),
                      textAlign: TextAlign.center,
                    ),
                  ],
                  const SizedBox(height: 24),
                  ElevatedButton(
                    style: ElevatedButton.styleFrom(
                      backgroundColor: vert,
                      foregroundColor: Colors.white,
                      padding: const EdgeInsets.symmetric(vertical: 14),
                      shape: RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(8),
                      ),
                    ),
                    onPressed: _chargement ? null : _seConnecter,
                    child: _chargement
                        ? const SizedBox(
                            height: 20,
                            width: 20,
                            child: CircularProgressIndicator(
                              color: Colors.white,
                              strokeWidth: 2,
                            ),
                          )
                        : const Text('Se connecter',
                            style: TextStyle(fontSize: 16)),
                  ),
                  const SizedBox(height: 16),
                  Row(
                    mainAxisAlignment: MainAxisAlignment.center,
                    children: [
                      const Text("Pas encore de compte ?"),
                      TextButton(
                        onPressed: () {
                          Navigator.of(context).push(
                            MaterialPageRoute(
                              builder: (_) => const InscriptionScreen(),
                            ),
                          );
                        },
                        child: Text(
                          'Inscrivez-vous',
                          style: TextStyle(
                              color: vert, fontWeight: FontWeight.bold),
                        ),
                      ),
                    ],
                  ),
                ],
              ),
            ),
          ),
        ),
      ),
    );
}
}

// =========================================================================
// ECRAN : Inscription
// =========================================================================

class InscriptionScreen extends StatefulWidget {
const InscriptionScreen({super.key});

@override
State<InscriptionScreen> createState() => _InscriptionScreenState();
}

class _InscriptionScreenState extends State<InscriptionScreen> {
final _formKey = GlobalKey<FormState>();
final _nomController = TextEditingController();
final _telephoneController = TextEditingController();
final _localisationController = TextEditingController();
final _motDePasseController = TextEditingController();
final _confirmationController = TextEditingController();
final _authService = AuthService();

RoleUtilisateur? _roleSelectionne;
bool _chargement = false;
bool _motDePasseVisible = false;
String? _erreur;

@override
void dispose() {
_nomController.dispose();
_telephoneController.dispose();
_localisationController.dispose();
_motDePasseController.dispose();
_confirmationController.dispose();
super.dispose();
}

Future<void> _sInscrire() async {
if (!_formKey.currentState!.validate()) return;

    if (_roleSelectionne == null) {
      setState(() => _erreur = 'Veuillez choisir votre rôle.');
      return;
    }
    if (_motDePasseController.text != _confirmationController.text) {
      setState(() => _erreur = 'Les mots de passe ne correspondent pas.');
      return;
    }

    setState(() {
      _chargement = true;
      _erreur = null;
    });

    final erreur = await _authService.inscrire(
      nom: _nomController.text.trim(),
      telephone: _telephoneController.text.trim(),
      localisation: _localisationController.text.trim(),
      role: _roleSelectionne!,
      motDePasse: _motDePasseController.text,
    );

    if (!mounted) return;
    setState(() => _chargement = false);

    if (erreur != null) {
      setState(() => _erreur = erreur);
    } else {
      Navigator.of(context).pushReplacement(
        MaterialPageRoute(builder: (_) => const AccueilScreen()),
      );
    }
}

@override
Widget build(BuildContext context) {
final vert = const Color(0xFF2E7D32);

    return Scaffold(
      appBar: AppBar(
        title: const Text('Créer un compte'),
        backgroundColor: vert,
        foregroundColor: Colors.white,
      ),
      body: SafeArea(
        child: SingleChildScrollView(
          padding: const EdgeInsets.all(24),
          child: Form(
            key: _formKey,
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.stretch,
              children: [
                const Text(
                  'Je suis un(e) :',
                  style: TextStyle(fontWeight: FontWeight.bold, fontSize: 16),
                ),
                const SizedBox(height: 10),
                Row(
                  children: RoleUtilisateur.values.map((role) {
                    final selectionne = _roleSelectionne == role;
                    IconData icone;
                    switch (role) {
                      case RoleUtilisateur.producteur:
                        icone = Icons.agriculture;
                        break;
                      case RoleUtilisateur.acheteur:
                        icone = Icons.shopping_cart;
                        break;
                      case RoleUtilisateur.transporteur:
                        icone = Icons.local_shipping;
                        break;
                    }
                    return Expanded(
                      child: Padding(
                        padding: const EdgeInsets.symmetric(horizontal: 4),
                        child: InkWell(
                          onTap: () => setState(() => _roleSelectionne = role),
                          borderRadius: BorderRadius.circular(10),
                          child: Container(
                            padding: const EdgeInsets.symmetric(vertical: 14),
                            decoration: BoxDecoration(
                              color: selectionne
                                  ? vert.withOpacity(0.1)
                                  : Colors.grey.shade100,
                              border: Border.all(
                                color: selectionne ? vert : Colors.grey.shade300,
                                width: selectionne ? 2 : 1,
                              ),
                              borderRadius: BorderRadius.circular(10),
                            ),
                            child: Column(
                              children: [
                                Icon(icone,
                                    color: selectionne ? vert : Colors.grey.shade600),
                                const SizedBox(height: 6),
                                Text(
                                  role.libelle,
                                  textAlign: TextAlign.center,
                                  style: TextStyle(
                                    fontSize: 12,
                                    fontWeight: selectionne
                                        ? FontWeight.bold
                                        : FontWeight.normal,
                                    color: selectionne ? vert : Colors.black87,
                                  ),
                                ),
                              ],
                            ),
                          ),
                        ),
                      ),
                    );
                  }).toList(),
                ),
                const SizedBox(height: 24),
                TextFormField(
                  controller: _nomController,
                  decoration: const InputDecoration(
                    labelText: 'Nom complet',
                    prefixIcon: Icon(Icons.person_outline),
                    border: OutlineInputBorder(),
                  ),
                  validator: (v) =>
                      (v == null || v.trim().isEmpty) ? 'Veuillez entrer votre nom' : null,
                ),
                const SizedBox(height: 16),
                TextFormField(
                  controller: _telephoneController,
                  keyboardType: TextInputType.phone,
                  decoration: const InputDecoration(
                    labelText: 'Numéro de téléphone',
                    hintText: 'Ex : 77 123 45 67',
                    prefixIcon: Icon(Icons.phone),
                    border: OutlineInputBorder(),
                  ),
                  validator: (v) {
                    if (v == null || v.trim().isEmpty) {
                      return 'Veuillez entrer votre numéro de téléphone';
                    }
                    if (v.trim().length < 9) {
                      return 'Numéro de téléphone invalide';
                    }
                    return null;
                  },
                ),
                const SizedBox(height: 16),
                TextFormField(
                  controller: _localisationController,
                  decoration: const InputDecoration(
                    labelText: 'Localisation (ville / région)',
                    hintText: 'Ex : Saint-Louis',
                    prefixIcon: Icon(Icons.location_on_outlined),
                    border: OutlineInputBorder(),
                  ),
                  validator: (v) => (v == null || v.trim().isEmpty)
                      ? 'Veuillez entrer votre localisation'
                      : null,
                ),
                const SizedBox(height: 16),
                TextFormField(
                  controller: _motDePasseController,
                  obscureText: !_motDePasseVisible,
                  decoration: InputDecoration(
                    labelText: 'Mot de passe',
                    prefixIcon: const Icon(Icons.lock_outline),
                    suffixIcon: IconButton(
                      icon: Icon(_motDePasseVisible
                          ? Icons.visibility_off
                          : Icons.visibility),
                      onPressed: () =>
                          setState(() => _motDePasseVisible = !_motDePasseVisible),
                    ),
                    border: const OutlineInputBorder(),
                  ),
                  validator: (v) {
                    if (v == null || v.isEmpty) return 'Veuillez entrer un mot de passe';
                    if (v.length < 4) return '4 caractères minimum';
                    return null;
                  },
                ),
                const SizedBox(height: 16),
                TextFormField(
                  controller: _confirmationController,
                  obscureText: !_motDePasseVisible,
                  decoration: const InputDecoration(
                    labelText: 'Confirmer le mot de passe',
                    prefixIcon: Icon(Icons.lock_outline),
                    border: OutlineInputBorder(),
                  ),
                  validator: (v) =>
                      (v == null || v.isEmpty) ? 'Veuillez confirmer le mot de passe' : null,
                ),
                if (_erreur != null) ...[
                  const SizedBox(height: 12),
                  Text(
                    _erreur!,
                    style: const TextStyle(color: Colors.red),
                    textAlign: TextAlign.center,
                  ),
                ],
                const SizedBox(height: 24),
                ElevatedButton(
                  style: ElevatedButton.styleFrom(
                    backgroundColor: vert,
                    foregroundColor: Colors.white,
                    padding: const EdgeInsets.symmetric(vertical: 14),
                    shape: RoundedRectangleBorder(
                      borderRadius: BorderRadius.circular(8),
                    ),
                  ),
                  onPressed: _chargement ? null : _sInscrire,
                  child: _chargement
                      ? const SizedBox(
                          height: 20,
                          width: 20,
                          child: CircularProgressIndicator(
                            color: Colors.white,
                            strokeWidth: 2,
                          ),
                        )
                      : const Text("S'inscrire", style: TextStyle(fontSize: 16)),
                ),
                const SizedBox(height: 12),
                TextButton(
                  onPressed: () => Navigator.of(context).pop(),
                  child: const Text("J'ai déjà un compte"),
                ),
              ],
            ),
          ),
        ),
      ),
    );
}
}

// =========================================================================
// ECRAN : Accueil (après connexion réussie)
// =========================================================================

class AccueilScreen extends StatefulWidget {
const AccueilScreen({super.key});

@override
State<AccueilScreen> createState() => _AccueilScreenState();
}

class _AccueilScreenState extends State<AccueilScreen> {
final _authService = AuthService();
Utilisateur? _utilisateur;

@override
void initState() {
super.initState();
_chargerUtilisateur();
}

Future<void> _chargerUtilisateur() async {
final u = await _authService.getUtilisateurConnecte();
setState(() => _utilisateur = u);
}

Future<void> _seDeconnecter() async {
await _authService.deconnecter();
if (!mounted) return;
Navigator.of(context).pushReplacement(
MaterialPageRoute(builder: (_) => const ConnexionScreen()),
);
}

@override
Widget build(BuildContext context) {
final vert = const Color(0xFF2E7D32);

    if (_utilisateur == null) {
      return const Scaffold(body: Center(child: CircularProgressIndicator()));
    }

    return Scaffold(
      appBar: AppBar(
        title: const Text('TerangaAgro'),
        backgroundColor: vert,
        foregroundColor: Colors.white,
        actions: [
          IconButton(
            icon: const Icon(Icons.logout),
            tooltip: 'Se déconnecter',
            onPressed: _seDeconnecter,
          ),
        ],
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Icon(Icons.check_circle, color: vert, size: 64),
            const SizedBox(height: 16),
            Text(
              'Bienvenue, ${_utilisateur!.nom} !',
              style: const TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
            ),
            const SizedBox(height: 8),
            Text('Rôle : ${_utilisateur!.role.libelle}'),
            Text('Localisation : ${_utilisateur!.localisation}'),
          ],
        ),
      ),
    );
}
}