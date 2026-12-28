<!DOCTYPE html>
<html lang="fr" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Maison Kora — Coiffure Afro Paris</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts: Playfair Display (élégance éditoriale) & Inter (lisibilité moderne) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500&display=swap" rel="stylesheet">

    <!-- EmailJS SDK (optionnel : décommentez et configurez dans le JS pour envoyer de vrais emails) -->
    <!-- <script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"></script> -->

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        cream: '#FAF8F5',
                        sand: '#F2EDE4',
                        espresso: '#1C1917',
                        charcoal: '#292524',
                        terracotta: '#B47B56',
                        'terracotta-dark': '#9A6340',
                        stone: '#78716C'
                    },
                    fontFamily: {
                        serif: ['"Playfair Display"', 'Georgia', 'serif'],
                        sans: ['"Inter"', 'system-ui', 'sans-serif']
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #FAF8F5;
            color: #1C1917;
            font-family: 'Inter', sans-serif;
            -webkit-font-smoothing: antialiased;
        }
        .font-serif {
            font-family: 'Playfair Display', Georgia, serif;
        }
        /* Transitions douces */
        .fade-in {
            animation: fadeIn 0.35s ease-out forwards;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }
        /* Personnalisation scrollbar discrète */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #FAF8F5;
        }
        ::-webkit-scrollbar-thumb {
            background: #D6CFC7;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #B47B56;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-terracotta/20 selection:text-espresso">

    <!-- ==================== HEADER / NAVIGATION ==================== -->
    <header class="sticky top-0 z-40 bg-cream/90 backdrop-blur-md border-b border-espresso/10">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between gap-4">
            <!-- Logo & Adresse -->
            <button onclick="switchView('client')" class="text-left group focus:outline-none">
                <div class="flex items-center gap-2.5">
                    <span class="font-serif text-xl sm:text-2xl font-semibold tracking-tight text-espresso group-hover:text-terracotta transition-colors">
                        Maison Kora
                    </span>
                    <span class="hidden sm:inline-block w-1.5 h-1.5 rounded-full bg-terracotta"></span>
                    <span class="hidden sm:inline-block text-xs uppercase tracking-widest text-stone font-medium">
                        Paris
                    </span>
                </div>
                <p id="header-address" class="text-[11px] sm:text-xs text-stone truncate max-w-[200px] sm:max-w-none">
                    42 Rue du Faubourg Saint-Denis, 75010 Paris
                </p>
            </button>

            <!-- Boutons de navigation -->
            <nav class="flex items-center gap-2 sm:gap-3">
                <button id="nav-client-btn" onclick="switchView('client')"
                    class="px-3.5 sm:px-4 py-2 rounded-full text-xs sm:text-sm font-medium transition-all bg-espresso text-cream shadow-sm">
                    Réserver
                </button>
                <button id="nav-admin-btn" onclick="switchView('admin')"
                    class="px-3.5 sm:px-4 py-2 rounded-full text-xs sm:text-sm font-medium transition-all border border-espresso/15 text-espresso hover:border-terracotta hover:text-terracotta flex items-center gap-1.5">
                    <!-- Icône Cadenas -->
                    <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
                        <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
                    </svg>
                    <span class="hidden sm:inline">Espace Coiffeuse</span>
                    <span class="sm:hidden">Admin</span>
                </button>
            </nav>
        </div>
    </header>

    <!-- ==================== NOTIFICATION TOAST (remplace alert) ==================== -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- ==================== VUE 1 : ESPACE CLIENT ==================== -->
    <main id="view-client" class="flex-1 fade-in">
        
        <!-- Hero Section -->
        <section class="relative overflow-hidden border-b border-espresso/5">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 py-12 sm:py-20 grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
                <div class="lg:col-span-7 space-y-6">
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sand text-terracotta-dark text-xs font-medium tracking-wide uppercase">
                        <span class="w-1.5 h-1.5 rounded-full bg-terracotta"></span>
                        Salon privé • Paris 10e
                    </div>
                    <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-semibold leading-[1.1] tracking-tight text-espresso">
                        L'art de la coiffure afro, <span class="italic text-terracotta">sublimé à Paris.</span>
                    </h1>
                    <p class="text-base sm:text-lg text-stone max-w-xl leading-relaxed">
                        Tresses protectrices, soins profonds et coiffures sur-mesure dans une atmosphère chaleureuse et intimiste. Réservez votre créneau en ligne en quelques instants.
                    </p>
                    <div class="flex flex-wrap items-center gap-4 pt-2">
                        <a href="#prestations" class="px-6 py-3.5 rounded-full bg-espresso text-cream text-sm font-medium hover:bg-terracotta transition-colors shadow-sm">
                            Découvrir les prestations
                        </a>
                        <a id="hero-maps-link" href="#" target="_blank" rel="noopener noreferrer"
                            class="px-5 py-3.5 rounded-full border border-espresso/15 text-espresso text-sm font-medium hover:border-terracotta hover:text-terracotta transition-colors inline-flex items-center gap-2">
                            <svg class="w-4 h-4 text-terracotta" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
                                <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
                            </svg>
                            Voir sur Google Maps
                        </a>
                    </div>
                </div>

                <!-- Carte visuelle éditoriale -->
                <div class="lg:col-span-5">
                    <div class="relative rounded-3xl overflow-hidden bg-sand aspect-[4/5] shadow-lg border border-espresso/5">
                        <img src="https://images.unsplash.com/photo-1580618672591-eb180b1a973f?auto=format&fit=crop&w=900&q=80"
                             alt="Coiffure afro élégante chez Maison Kora Paris"
                             class="w-full h-full object-cover"
                             onerror="this.src='https://placehold.co/600x750/EAE3D8/1C1917?text=Maison+Kora+Paris'">
                        <div class="absolute inset-0 bg-gradient-to-t from-espresso/70 via-espresso/10 to-transparent"></div>
                        <div class="absolute bottom-6 left-6 right-6 text-cream">
                            <p class="text-xs uppercase tracking-widest text-cream/80 mb-1">Horaires du salon</p>
                            <p class="font-serif text-xl">Mardi — Samedi • 09h00 à 20h00</p>
                            <p class="text-xs text-cream/80 mt-1">Confirmation immédiate par e-mail avec itinéraire</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section Prestations -->
        <section id="prestations" class="max-w-6xl mx-auto px-4 sm:px-6 py-16 sm:py-20">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-10">
                <div>
                    <p class="text-xs uppercase tracking-widest text-terracotta font-semibold mb-2">La Carte</p>
                    <h2 class="font-serif text-3xl sm:text-4xl font-semibold text-espresso">Nos Prestations</h2>
                </div>
                <p class="text-sm text-stone max-w-md">
                    Sélectionnez la coiffure souhaitée pour afficher les dates et créneaux disponibles en temps réel.
                </p>
            </div>

            <!-- Grille générée dynamiquement par JS -->
            <div id="services-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>
        </section>

        <!-- Section Formulaire de Réservation (s'affiche au clic sur "Choisir") -->
        <section id="booking-section" class="hidden max-w-4xl mx-auto px-4 sm:px-6 pb-20 fade-in">
            <div class="bg-white rounded-3xl border border-espresso/10 shadow-sm overflow-hidden">
                <!-- En-tête de la réservation -->
                <div class="bg-sand/60 px-6 sm:px-8 py-6 border-b border-espresso/10 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <p class="text-xs uppercase tracking-widest text-terracotta font-semibold mb-1">Réservation</p>
                        <h3 id="booking-service-title" class="font-serif text-2xl sm:text-3xl font-semibold text-espresso">—</h3>
                        <p id="booking-service-meta" class="text-sm text-stone mt-1">—</p>
                    </div>
                    <button onclick="closeBooking()" class="self-start sm:self-center text-xs font-medium text-stone hover:text-espresso underline underline-offset-4">
                        Changer de prestation
                    </button>
                </div>

                <!-- Formulaire -->
                <form id="booking-form" onsubmit="handleBookingSubmit(event)" class="p-6 sm:p-8 space-y-8">
                    
                    <!-- Étape 1 : Choix de la date -->
                    <div class="space-y-3">
                        <label for="booking-date" class="flex items-center gap-2 text-sm font-semibold text-espresso">
                            <span class="w-6 h-6 rounded-full bg-espresso text-cream text-xs flex items-center justify-center">1</span>
                            Choisissez votre date
                        </label>
                        <input type="date" id="booking-date" required onchange="renderAvailableSlots()"
                            class="w-full sm:w-72 px-4 py-3 rounded-xl border border-espresso/15 bg-cream/40 text-espresso text-sm focus:outline-none focus:border-terracotta focus:ring-2 focus:ring-terracotta/20 transition-all">
                        <p id="date-blocked-msg" class="hidden text-xs text-red-700 bg-red-50 border border-red-200 rounded-lg px-3 py-2">
                            Le salon est fermé / indisponible à cette date. Merci de choisir un autre jour.
                        </p>
                    </div>

                    <!-- Étape 2 : Choix du créneau horaire -->
                    <div class="space-y-3">
                        <div class="flex items-center justify-between">
                            <span class="flex items-center gap-2 text-sm font-semibold text-espresso">
                                <span class="w-6 h-6 rounded-full bg-espresso text-cream text-xs flex items-center justify-center">2</span>
                                Choisissez un créneau disponible
                            </span>
                            <span id="slots-count-badge" class="text-xs text-stone"></span>
                        </div>
                        <div id="booking-slots-grid" class="grid grid-cols-3 sm:grid-cols-4 md:grid-cols-5 gap-2.5"></div>
                        <input type="hidden" id="booking-time" required>
                    </div>

                    <!-- Étape 3 : Coordonnées de la cliente -->
                    <div class="space-y-4">
                        <span class="flex items-center gap-2 text-sm font-semibold text-espresso">
                            <span class="w-6 h-6 rounded-full bg-espresso text-cream text-xs flex items-center justify-center">3</span>
                            Vos coordonnées
                        </span>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label for="client-name" class="block text-xs font-medium text-stone mb-1.5">Prénom & Nom *</label>
                                <input type="text" id="client-name" required placeholder="Ex: Aminata Diallo"
                                    class="w-full px-4 py-3 rounded-xl border border-espresso/15 bg-cream/40 text-sm focus:outline-none focus:border-terracotta focus:ring-2 focus:ring-terracotta/20">
                            </div>
                            <div>
                                <label for="client-phone" class="block text-xs font-medium text-stone mb-1.5">Téléphone *</label>
                                <input type="tel" id="client-phone" required placeholder="Ex: 06 12 34 56 78"
                                    class="w-full px-4 py-3 rounded-xl border border-espresso/15 bg-cream/40 text-sm focus:outline-none focus:border-terracotta focus:ring-2 focus:ring-terracotta/20">
                            </div>
                            <div class="sm:col-span-2">
                                <label for="client-email" class="block text-xs font-medium text-stone mb-1.5">Adresse e-mail (pour la confirmation & le lien Maps) *</label>
                                <input type="email" id="client-email" required placeholder="Ex: aminata@exemple.fr"
                                    class="w-full px-4 py-3 rounded-xl border border-espresso/15 bg-cream/40 text-sm focus:outline-none focus:border-terracotta focus:ring-2 focus:ring-terracotta/20">
                            </div>
                            <div class="sm:col-span-2">
                                <label for="client-note" class="block text-xs font-medium text-stone mb-1.5">Précision ou demande particulière (optionnel)</label>
                                <textarea id="client-note" rows="2" placeholder="Longueur souhaitée, couleur de mèches, etc."
                                    class="w-full px-4 py-3 rounded-xl border border-espresso/15 bg-cream/40 text-sm focus:outline-none focus:border-terracotta focus:ring-2 focus:ring-terracotta/20"></textarea>
                            </div>
                        </div>
                    </div>

                    <!-- Bouton de validation -->
                    <div class="pt-2 flex flex-col sm:flex-row items-center justify-between gap-4 border-t border-espresso/10">
                        <p class="text-xs text-stone">
                            Le créneau sera immédiatement réservé et un récapitulatif sera généré.
                        </p>
                        <button type="submit" id="submit-booking-btn"
                            class="w-full sm:w-auto px-8 py-3.5 rounded-full bg-terracotta hover:bg-terracotta-dark text-white text-sm font-medium transition-colors shadow-sm">
                            Confirmer mon rendez-vous
                        </button>
                    </div>
                </form>
            </div>
        </section>

        <!-- Section Confirmation & Aperçu de l'Email envoyé -->
        <section id="confirmation-section" class="hidden max-w-4xl mx-auto px-4 sm:px-6 pb-20 fade-in">
            <div class="bg-white rounded-3xl border border-espresso/10 shadow-sm p-6 sm:p-10 space-y-8">
                <!-- Message succès -->
                <div class="text-center max-w-lg mx-auto space-y-3">
                    <div class="w-14 h-14 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200 flex items-center justify-center mx-auto">
                        <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path>
                        </svg>
                    </div>
                    <h3 class="font-serif text-3xl font-semibold text-espresso">Rendez-vous confirmé !</h3>
                    <p class="text-sm text-stone">
                        Merci <span id="conf-client-name-inline" class="font-medium text-espresso"></span>, votre créneau est bien enregistré dans l'agenda du salon.
                    </p>
                </div>

                <!-- Aperçu interactif de l'email envoyé -->
                <div class="rounded-2xl border border-espresso/15 bg-cream/60 overflow-hidden">
                    <div class="bg-sand px-5 py-3 border-b border-espresso/10 flex flex-wrap items-center justify-between gap-2 text-xs">
                        <span class="font-semibold text-espresso flex items-center gap-1.5">
                            <svg class="w-4 h-4 text-terracotta" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
                            </svg>
                            Aperçu de l'e-mail de confirmation envoyé à la cliente
                        </span>
                        <span id="email-preview-to" class="text-stone"></span>
                    </div>
                    <div class="p-5 sm:p-7 space-y-4 text-sm text-charcoal leading-relaxed bg-white">
                        <p class="text-xs text-stone border-b border-espresso/5 pb-3">
                            <strong>Objet :</strong> Confirmation de votre rendez-vous — <span id="email-subject-salon">Maison Kora Paris</span>
                        </p>
                        <p>Bonjour <strong id="email-body-name"></strong>,</p>
                        <p>Nous avons le plaisir de vous confirmer votre rendez-vous chez <strong>Maison Kora — Coiffure Afro Paris</strong> :</p>
                        <div class="bg-cream rounded-xl p-4 border border-espresso/10 space-y-1.5 text-sm">
                            <p><strong>Prestation :</strong> <span id="email-body-service"></span></p>
                            <p><strong>Date :</strong> <span id="email-body-date"></span></p>
                            <p><strong>Heure :</strong> <span id="email-body-time"></span></p>
                            <p><strong>Tarif indicatif :</strong> <span id="email-body-price"></span></p>
                        </div>
                        <div class="pt-1 space-y-2">
                            <p><strong>Adresse du salon :</strong><br><span id="email-body-address"></span></p>
                            <a id="email-body-maps" href="#" target="_blank" rel="noopener noreferrer"
                                class="inline-flex items-center gap-2 px-4 py-2.5 rounded-full bg-espresso text-cream text-xs font-medium hover:bg-terracotta transition-colors">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
                                </svg>
                                Ouvrir l'itinéraire dans Google Maps
                            </a>
                        </div>
                        <p class="text-xs text-stone pt-3 border-t border-espresso/5">
                            En cas d'empêchement, merci de prévenir le salon au moins 24h à l'avance.<br>À très vite,<br><strong class="text-espresso">L'équipe Maison Kora Paris</strong>
                        </p>
                    </div>
                </div>

                <!-- Actions -->
                <div class="flex flex-wrap items-center justify-center gap-3">
                    <button onclick="resetToClientHome()"
                        class="px-6 py-3 rounded-full bg-espresso text-cream text-sm font-medium hover:bg-terracotta transition-colors">
                        Prendre un autre rendez-vous
                    </button>
                    <button onclick="switchView('admin')"
                        class="px-6 py-3 rounded-full border border-espresso/15 text-espresso text-sm font-medium hover:border-terracotta hover:text-terracotta transition-colors">
                        Voir dans l'Espace Coiffeuse
                    </button>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== VUE 2 : ESPACE COIFFEUSE (ADMIN) ==================== -->
    <main id="view-admin" class="hidden flex-1 max-w-6xl w-full mx-auto px-4 sm:px-6 py-10 sm:py-14 fade-in">
        
        <!-- Écran de connexion par code PIN -->
        <div id="admin-login-panel" class="max-w-md mx-auto mt-6 bg-white rounded-3xl border border-espresso/10 shadow-sm p-8 text-center space-y-6">
            <div class="w-14 h-14 rounded-2xl bg-sand text-terracotta flex items-center justify-center mx-auto">
                <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                    <rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
                    <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
                </svg>
            </div>
            <div>
                <h2 class="font-serif text-3xl font-semibold text-espresso">Espace Coiffeuse</h2>
                <p class="text-sm text-stone mt-1.5">Entrez votre code PIN personnel pour gérer vos rendez-vous et vos disponibilités.</p>
            </div>

            <form onsubmit="handleAdminLogin(event)" class="space-y-4">
                <div>
                    <input type="password" id="admin-pin-input" maxlength="8" inputmode="numeric" placeholder="••••"
                        class="w-48 mx-auto text-center text-2xl tracking-[0.4em] font-semibold px-4 py-3 rounded-2xl border border-espresso/15 bg-cream focus:outline-none focus:border-terracotta focus:ring-2 focus:ring-terracotta/20">
                    <p id="admin-pin-error" class="hidden text-xs text-red-600 mt-2">Code PIN incorrect. Réessayez.</p>
                </div>
                <button type="submit"
                    class="w-full py-3.5 rounded-full bg-espresso text-cream text-sm font-medium hover:bg-terracotta transition-colors">
                    Se connecter
                </button>
            </form>

            <div class="pt-4 border-t border-espresso/5 text-xs text-stone">
                Code de démonstration : <strong class="text-espresso font-mono bg-sand px-2 py-0.5 rounded">1234</strong><br>
                (Modifiable dans <code class="text-[11px]">CONFIG.adminPin</code> en haut du code)
            </div>
        </div>

        <!-- Tableau de bord Coiffeuse (affiché après connexion) -->
        <div id="admin-dashboard-panel" class="hidden space-y-8">
            
            <!-- En-tête du dashboard -->
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-6 border-b border-espresso/10">
                <div>
                    <p class="text-xs uppercase tracking-widest text-terracotta font-semibold mb-1">Espace Privé</p>
                    <h2 class="font-serif text-3xl font-semibold text-espresso">Tableau de bord</h2>
                </div>
                <div class="flex items-center gap-3">
                    <button onclick="openManualBookingModal()"
                        class="px-4 py-2.5 rounded-full bg-terracotta hover:bg-terracotta-dark text-white text-xs sm:text-sm font-medium transition-colors shadow-sm">
                        + Ajouter un RDV manuel
                    </button>
                    <button onclick="handleAdminLogout()"
                        class="px-4 py-2.5 rounded-full border border-espresso/15 text-espresso hover:bg-sand text-xs sm:text-sm font-medium transition-colors">
                        Déconnexion
                    </button>
                </div>
            </div>

            <!-- Indicateurs clés (Stats rapides) -->
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
                <div class="bg-white p-5 rounded-2xl border border-espresso/10">
                    <p class="text-xs text-stone">RDV à venir</p>
                    <p id="stat-upcoming" class="font-serif text-3xl font-semibold text-espresso mt-1">0</p>
                </div>
                <div class="bg-white p-5 rounded-2xl border border-espresso/10">
                    <p class="text-xs text-stone">Terminés</p>
                    <p id="stat-done" class="font-serif text-3xl font-semibold text-emerald-700 mt-1">0</p>
                </div>
                <div class="bg-white p-5 rounded-2xl border border-espresso/10">
                    <p class="text-xs text-stone">Créneaux ouverts / jour</p>
                    <p id="stat-slots" class="font-serif text-3xl font-semibold text-terracotta mt-1">0</p>
                </div>
                <div class="bg-white p-5 rounded-2xl border border-espresso/10">
                    <p class="text-xs text-stone">Jours bloqués</p>
                    <p id="stat-blocked" class="font-serif text-3xl font-semibold text-stone mt-1">0</p>
                </div>
            </div>

            <!-- Onglets -->
            <div class="flex items-center gap-2 border-b border-espresso/10">
                <button id="tab-appointments-btn" onclick="switchAdminTab('appointments')"
                    class="px-5 py-3 text-sm font-medium border-b-2 border-espresso text-espresso transition-colors">
                    Rendez-vous
                </button>
                <button id="tab-availability-btn" onclick="switchAdminTab('availability')"
                    class="px-5 py-3 text-sm font-medium border-b-2 border-transparent text-stone hover:text-espresso transition-colors">
                    Disponibilités
                </button>
            </div>

            <!-- ONGLET 1 : Liste des rendez-vous -->
            <div id="admin-tab-appointments" class="space-y-4">
                <div class="bg-white rounded-2xl border border-espresso/10 overflow-hidden shadow-sm">
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="bg-sand/60 border-b border-espresso/10 text-xs uppercase tracking-wider text-stone">
                                    <th class="py-3.5 px-5 font-semibold">Date & Heure</th>
                                    <th class="py-3.5 px-5 font-semibold">Cliente</th>
                                    <th class="py-3.5 px-5 font-semibold">Prestation</th>
                                    <th class="py-3.5 px-5 font-semibold">Statut</th>
                                    <th class="py-3.5 px-5 font-semibold text-right">Actions</th>
                                </tr>
                            </thead>
                            <tbody id="admin-appointments-body" class="divide-y divide-espresso/5 text-sm"></tbody>
                        </table>
                    </div>
                    <div id="admin-empty-appointments" class="hidden p-12 text-center text-stone text-sm">
                        Aucun rendez-vous enregistré pour le moment.
                    </div>
                </div>
            </div>

            <!-- ONGLET 2 : Gestion des disponibilités -->
            <div id="admin-tab-availability" class="hidden grid grid-cols-1 lg:grid-cols-2 gap-6">
                
                <!-- Créneaux horaires -->
                <div class="bg-white rounded-2xl border border-espresso/10 p-6 space-y-5">
                    <div>
                        <h3 class="font-serif text-xl font-semibold text-espresso">Créneaux horaires proposés</h3>
                        <p class="text-xs text-stone mt-1">
                            Cliquez sur un horaire pour l'activer ou le désactiver. Les changements sont immédiatement visibles par les clientes.
                        </p>
                    </div>
                    <div id="admin-slots-toggle-grid" class="grid grid-cols-3 sm:grid-cols-4 gap-2.5"></div>
                </div>

                <!-- Jours fermés / Vacances -->
                <div class="bg-white rounded-2xl border border-espresso/10 p-6 space-y-5">
                    <div>
                        <h3 class="font-serif text-xl font-semibold text-espresso">Bloquer des jours (congés / fermé)</h3>
                        <p class="text-xs text-stone mt-1">
                            Les dates ajoutées ici ne pourront plus être réservées sur l'espace client.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-2">
                        <input type="date" id="block-date-input"
                            class="flex-1 min-w-[180px] px-4 py-2.5 rounded-xl border border-espresso/15 bg-cream text-sm focus:outline-none focus:border-terracotta">
                        <button onclick="addBlockedDate()"
                            class="px-5 py-2.5 rounded-xl bg-espresso text-cream text-sm font-medium hover:bg-terracotta transition-colors">
                            Bloquer cette date
                        </button>
                    </div>
                    <div id="admin-blocked-dates-list" class="flex flex-wrap gap-2 pt-2"></div>
                </div>
            </div>
        </div>
    </main>

    <!-- ==================== MODAL : AJOUTER UN RDV MANUEL ==================== -->
    <div id="manual-modal" class="hidden fixed inset-0 z-50 bg-espresso/50 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-8 shadow-xl space-y-5 fade-in">
            <div class="flex items-center justify-between">
                <h3 class="font-serif text-2xl font-semibold text-espresso">Ajouter un RDV manuel</h3>
                <button onclick="closeManualBookingModal()" class="text-stone hover:text-espresso p-1">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"></path>
                    </svg>
                </button>
            </div>
            <form onsubmit="handleManualBookingSubmit(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-medium text-stone mb-1">Prestation</label>
                    <select id="manual-service" required class="w-full px-3.5 py-2.5 rounded-xl border border-espresso/15 bg-cream text-sm"></select>
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-medium text-stone mb-1">Date</label>
                        <input type="date" id="manual-date" required class="w-full px-3.5 py-2.5 rounded-xl border border-espresso/15 bg-cream text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-stone mb-1">Heure</label>
                        <select id="manual-time" required class="w-full px-3.5 py-2.5 rounded-xl border border-espresso/15 bg-cream text-sm"></select>
                    </div>
                </div>
                <div>
                    <label class="block text-xs font-medium text-stone mb-1">Nom de la cliente</label>
                    <input type="text" id="manual-name" required placeholder="Ex: Fatou S." class="w-full px-3.5 py-2.5 rounded-xl border border-espresso/15 bg-cream text-sm">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-medium text-stone mb-1">Téléphone</label>
                        <input type="tel" id="manual-phone" placeholder="06..." class="w-full px-3.5 py-2.5 rounded-xl border border-espresso/15 bg-cream text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-stone mb-1">Email (optionnel)</label>
                        <input type="email" id="manual-email" placeholder="client@..." class="w-full px-3.5 py-2.5 rounded-xl border border-espresso/15 bg-cream text-sm">
                    </div>
                </div>
                <div class="flex justify-end gap-2 pt-2">
                    <button type="button" onclick="closeManualBookingModal()" class="px-5 py-2.5 rounded-full border border-espresso/15 text-sm">Annuler</button>
                    <button type="submit" class="px-6 py-2.5 rounded-full bg-espresso text-cream text-sm font-medium hover:bg-terracotta">Enregistrer</button>
                </div>
            </form>
        </div>
    </div>

    <!-- ==================== FOOTER ==================== -->
    <footer class="mt-auto border-t border-espresso/10 bg-sand/40 py-8">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-stone">
            <p>© <span id="footer-year"></span> <strong class="text-espresso">Maison Kora — Coiffure Afro Paris</strong>. Tous droits réservés.</p>
            <p id="footer-address">42 Rue du Faubourg Saint-Denis, 75010 Paris</p>
        </div>
    </footer>

    <!-- ==================== JAVASCRIPT ==================== -->
    <script>
        /**
         * =====================================================================
         *  ZONE DE CONFIGURATION FACILEMENT MODIFIABLE
         *  Modifiez ici le nom, l'adresse, le lien Google Maps, le code PIN,
         *  les créneaux horaires et vos prestations (prix, durées, photos).
         * =====================================================================
         */
        const CONFIG = {
            salonName: "Maison Kora — Coiffure Afro Paris",
            address: "42 Rue du Faubourg Saint-Denis, 75010 Paris",
            googleMapsUrl: "https://www.google.com/maps/search/?api=1&query=42+Rue+du+Faubourg+Saint-Denis+75010+Paris",
            adminPin: "1234", // Changez ce code pour sécuriser l'Espace Coiffeuse
            
            // Tous les créneaux horaires possibles dans une journée
            allPossibleSlots: ["09:00", "10:30", "12:00", "14:00", "15:30", "17:00", "18:30"],

            // Liste des prestations affichées sur le site
            services: [
                {
                    id: "knotless-braids",
                    name: "Knotless Braids",
                    duration: "3h30",
                    price: 110,
                    description: "Tresses sans nœuds ultra légères, résultat naturel et confortable dès la pose.",
                    image: "https://images.unsplash.com/photo-1616683693504-3ea7e9ad6fec?auto=format&fit=crop&w=700&q=80"
                },
                {
                    id: "fulani-braids",
                    name: "Fulani Braids",
                    duration: "3h00",
                    price: 95,
                    description: "Nattes collées travaillées sur le devant et longueurs fluides à l'arrière.",
                    image: "https://images.unsplash.com/photo-1595476108010-b4d1f102b1b1?auto=format&fit=crop&w=700&q=80"
                },
                {
                    id: "locks-retwist",
                    name: "Locks / Retwist",
                    duration: "2h00",
                    price: 70,
                    description: "Shampoing purifiant, hydratation et reprise soignée des racines au crochet ou twist.",
                    image: "https://images.unsplash.com/photo-1522337360788-8b13dee7a37e?auto=format&fit=crop&w=700&q=80"
                },
                {
                    id: "vanilles-twists",
                    name: "Vanilles / Twists",
                    duration: "2h30",
                    price: 85,
                    description: "Vanilles souples et définies sur cheveux naturels ou avec rajouts légers.",
                    image: "https://images.unsplash.com/photo-1582095133179-bfd08e2fc6b3?auto=format&fit=crop&w=700&q=80"
                },
                {
                    id: "soin-silk-press",
                    name: "Soin Profond & Silk Press",
                    duration: "2h00",
                    price: 80,
                    description: "Masque vapeur intense, massage du cuir chevelu et brushing soyeux sans agresser la boucle.",
                    image: "https://images.unsplash.com/photo-1519699047748-de8e457a634e?auto=format&fit=crop&w=700&q=80"
                }
            ]
        };

        /**
         * Clés de stockage localStorage
         */
        const STORAGE_KEYS = {
            appointments: "maison_kora_appointments_v1",
            activeSlots: "maison_kora_active_slots_v1",
            blockedDates: "maison_kora_blocked_dates_v1"
        };

        // État global en mémoire
        let state = {
            appointments: [],
            activeSlots: [],
            blockedDates: [],
            selectedService: null,
            selectedTime: null,
            isAdminLoggedIn: false
        };

        /**
         * Initialisation de l'application au chargement
         */
        document.addEventListener("DOMContentLoaded", () => {
            // Appliquer les infos de CONFIG
            document.getElementById("header-address").textContent = CONFIG.address;
            document.getElementById("footer-address").textContent = CONFIG.address;
            document.getElementById("footer-year").textContent = new Date().getFullYear();
            document.getElementById("hero-maps-link").href = CONFIG.googleMapsUrl;

            // Charger les données sauvegardées (ou créer des données de démo si vide)
            loadState();

            // Définir la date par défaut (demain) sur le sélecteur
            const tomorrow = new Date();
            tomorrow.setDate(tomorrow.getDate() + 1);
            const tomorrowStr = tomorrow.toISOString().split("T")[0];
            const dateInput = document.getElementById("booking-date");
            dateInput.min = new Date().toISOString().split("T")[0];
            dateInput.value = tomorrowStr;

            // Afficher les prestations
            renderServices();
            populateManualModalSelects();
        });

        /**
         * Charge l'état depuis localStorage
         */
        function loadState() {
            const savedAppointments = localStorage.getItem(STORAGE_KEYS.appointments);
            const savedSlots = localStorage.getItem(STORAGE_KEYS.activeSlots);
            const savedBlocked = localStorage.getItem(STORAGE_KEYS.blockedDates);

            state.appointments = savedAppointments ? JSON.parse(savedAppointments) : [];
            state.activeSlots = savedSlots ? JSON.parse(savedSlots) : [...CONFIG.allPossibleSlots];
            state.blockedDates = savedBlocked ? JSON.parse(savedBlocked) : [];
        }

        function saveState() {
            localStorage.setItem(STORAGE_KEYS.appointments, JSON.stringify(state.appointments));
            localStorage.setItem(STORAGE_KEYS.activeSlots, JSON.stringify(state.activeSlots));
            localStorage.setItem(STORAGE_KEYS.blockedDates, JSON.stringify(state.blockedDates));
        }

        /**
         * Navigation entre Espace Client et Espace Coiffeuse
         */
        function switchView(view) {
            const clientView = document.getElementById("view-client");
            const adminView = document.getElementById("view-admin");
            const clientBtn = document.getElementById("nav-client-btn");
            const adminBtn = document.getElementById("nav-admin-btn");

            if (view === "client") {
                clientView.classList.remove("hidden");
                adminView.classList.add("hidden");
                clientBtn.className = "px-3.5 sm:px-4 py-2 rounded-full text-xs sm:text-sm font-medium transition-all bg-espresso text-cream shadow-sm";
                adminBtn.className = "px-3.5 sm:px-4 py-2 rounded-full text-xs sm:text-sm font-medium transition-all border border-espresso/15 text-espresso hover:border-terracotta hover:text-terracotta flex items-center gap-1.5";
                if (state.selectedService) renderAvailableSlots();
            } else {
                clientView.classList.add("hidden");
                adminView.classList.remove("hidden");
                adminBtn.className = "px-3.5 sm:px-4 py-2 rounded-full text-xs sm:text-sm font-medium transition-all bg-espresso text-cream shadow-sm flex items-center gap-1.5";
                clientBtn.className = "px-3.5 sm:px-4 py-2 rounded-full text-xs sm:text-sm font-medium transition-all border border-espresso/15 text-espresso hover:border-terracotta hover:text-terracotta";
                if (state.isAdminLoggedIn) renderAdminDashboard();
            }
            window.scrollTo({ top: 0, behavior: "smooth" });
        }

        /**
         * Affichage de la grille des prestations (Espace Client)
         */
        function renderServices() {
            const grid = document.getElementById("services-grid");
            grid.innerHTML = CONFIG.services.map(service => `
                <article class="group bg-white rounded-3xl border border-espresso/10 overflow-hidden flex flex-col hover:border-terracotta/50 hover:shadow-md transition-all">
                    <div class="relative aspect-[4/3] bg-sand overflow-hidden">
                        <img src="${service.image}" alt="${service.name}"
                             class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                             onerror="this.src='https://placehold.co/600x450/EAE3D8/1C1917?text=${encodeURIComponent(service.name)}'">
                        <span class="absolute top-3 right-3 px-3 py-1 rounded-full bg-cream/95 backdrop-blur text-espresso text-xs font-semibold shadow-sm">
                            ${service.price} €
                        </span>
                    </div>
                    <div class="p-6 flex flex-col flex-1 justify-between gap-4">
                        <div class="space-y-2">
                            <div class="flex items-center justify-between gap-2">
                                <h3 class="font-serif text-xl font-semibold text-espresso">${service.name}</h3>
                                <span class="text-xs text-stone font-medium shrink-0">⏱ ${service.duration}</span>
                            </div>
                            <p class="text-sm text-stone leading-relaxed">${service.description}</p>
                        </div>
                        <button onclick="selectService('${service.id}')"
                            class="w-full py-3 rounded-full border border-espresso text-espresso text-sm font-medium hover:bg-espresso hover:text-cream transition-colors">
                            Choisir cette prestation
                        </button>
                    </div>
                </article>
            `).join("");
        }

        /**
         * Ouvre le formulaire de réservation pour une prestation donnée
         */
        function selectService(serviceId) {
            const service = CONFIG.services.find(s => s.id === serviceId);
            if (!service) return;

            state.selectedService = service;
            state.selectedTime = null;
            document.getElementById("booking-time").value = "";

            document.getElementById("booking-service-title").textContent = service.name;
            document.getElementById("booking-service-meta").textContent = `Durée : ${service.duration} • Tarif : ${service.price} €`;

            document.getElementById("confirmation-section").classList.add("hidden");
            const section = document.getElementById("booking-section");
            section.classList.remove("hidden");

            renderAvailableSlots();
            section.scrollIntoView({ behavior: "smooth", block: "start" });
        }

        function closeBooking() {
            document.getElementById("booking-section").classList.add("hidden");
            state.selectedService = null;
            document.getElementById("prestations").scrollIntoView({ behavior: "smooth" });
        }

        /**
         * Affiche dynamiquement les créneaux disponibles selon la date et les réglages de la coiffeuse
         */
        function renderAvailableSlots() {
            const dateStr = document.getElementById("booking-date").value;
            const slotsGrid = document.getElementById("booking-slots-grid");
            const blockedMsg = document.getElementById("date-blocked-msg");
            const countBadge = document.getElementById("slots-count-badge");

            state.selectedTime = null;
            document.getElementById("booking-time").value = "";

            // Vérifier si la date est bloquée par la coiffeuse
            if (state.blockedDates.includes(dateStr)) {
                blockedMsg.classList.remove("hidden");
                slotsGrid.innerHTML = "";
                countBadge.textContent = "0 créneau";
                return;
            } else {
                blockedMsg.classList.add("hidden");
            }

            // Créneaux déjà réservés ce jour-là (non annulés)
            const bookedTimes = state.appointments
                .filter(apt => apt.date === dateStr)
                .map(apt => apt.time);

            // Filtrer les créneaux actifs qui ne sont pas réservés
            const availableTimes = state.activeSlots.filter(time => !bookedTimes.includes(time));
            countBadge.textContent = `${availableTimes.length} disponible${availableTimes.length > 1 ? "s" : ""}`;

            if (availableTimes.length === 0) {
                slotsGrid.innerHTML = `
                    <div class="col-span-full text-sm text-stone bg-sand/50 border border-espresso/10 rounded-xl p-4 text-center">
                        Plus aucun créneau disponible à cette date. Essayez un autre jour.
                    </div>
                `;
                return;
            }

            slotsGrid.innerHTML = availableTimes.map(time => `
                <button type="button" onclick="selectTimeSlot('${time}', this)"
                    class="slot-btn py-2.5 px-3 rounded-xl border border-espresso/15 bg-white text-espresso text-sm font-medium hover:border-terracotta transition-all">
                    ${time}
                </button>
            `).join("");
        }

        function selectTimeSlot(time, btnEl) {
            state.selectedTime = time;
            document.getElementById("booking-time").value = time;

            document.querySelectorAll(".slot-btn").forEach(btn => {
                btn.classList.remove("bg-espresso", "text-cream", "border-espresso");
                btn.classList.add("bg-white", "text-espresso", "border-espresso/15");
            });
            btnEl.classList.remove("bg-white", "text-espresso", "border-espresso/15");
            btnEl.classList.add("bg-espresso", "text-cream", "border-espresso");
        }

        /**
         * Soumission du formulaire client
         */
        function handleBookingSubmit(event) {
            event.preventDefault();

            const date = document.getElementById("booking-date").value;
            const time = document.getElementById("booking-time").value;
            const clientName = document.getElementById("client-name").value.trim();
            const clientPhone = document.getElementById("client-phone").value.trim();
            const clientEmail = document.getElementById("client-email").value.trim();
            const clientNote = document.getElementById("client-note").value.trim();

            if (!time) {
                showToast("Merci de sélectionner un créneau horaire.", "error");
                return;
            }

            const newAppointment = {
                id: "rdv_" + Date.now(),
                serviceId: state.selectedService.id,
                serviceName: state.selectedService.name,
                servicePrice: state.selectedService.price,
                date,
                time,
                clientName,
                clientPhone,
                clientEmail,
                note: clientNote,
                status: "Confirmé",
                createdAt: new Date().toISOString()
            };

            state.appointments.push(newAppointment);
            saveState();

            /**
             * =================================================================
             *  ENVOI D'EMAIL RÉEL VIA EMAILJS (PRÊT À L'EMPLOI)
             *  1. Créez un compte gratuit sur https://www.emailjs.com/
             *  2. Décommentez la balise <script> EmailJS dans le <head>
             *  3. Remplacez YOUR_PUBLIC_KEY, YOUR_SERVICE_ID et YOUR_TEMPLATE_ID
             * =================================================================
             *
             * emailjs.init("YOUR_PUBLIC_KEY");
             * emailjs.send("YOUR_SERVICE_ID", "YOUR_TEMPLATE_ID", {
             *     to_name: newAppointment.clientName,
             *     to_email: newAppointment.clientEmail,
             *     service_name: newAppointment.serviceName,
             *     appointment_date: formatDateFR(newAppointment.date),
             *     appointment_time: newAppointment.time,
             *     salon_address: CONFIG.address,
             *     maps_link: CONFIG.googleMapsUrl
             * }).then(() => {
             *     console.log("E-mail envoyé avec succès !");
             * }).catch(err => {
             *     console.error("Erreur lors de l'envoi de l'e-mail :", err);
             * });
             */

            // Afficher l'écran de confirmation et l'aperçu de l'email
            showConfirmation(newAppointment);
            showToast("Rendez-vous confirmé avec succès !");
            document.getElementById("booking-form").reset();
        }

        function showConfirmation(apt) {
            document.getElementById("booking-section").classList.add("hidden");
            const confSection = document.getElementById("confirmation-section");
            confSection.classList.remove("hidden");

            const formattedDate = formatDateFR(apt.date);

            document.getElementById("conf-client-name-inline").textContent = apt.clientName;
            document.getElementById("email-preview-to").textContent = `À : ${apt.clientEmail}`;
            document.getElementById("email-subject-salon").textContent = CONFIG.salonName;
            document.getElementById("email-body-name").textContent = apt.clientName;
            document.getElementById("email-body-service").textContent = apt.serviceName;
            document.getElementById("email-body-date").textContent = formattedDate;
            document.getElementById("email-body-time").textContent = apt.time;
            document.getElementById("email-body-price").textContent = `${apt.servicePrice} €`;
            document.getElementById("email-body-address").textContent = CONFIG.address;
            document.getElementById("email-body-maps").href = CONFIG.googleMapsUrl;

            confSection.scrollIntoView({ behavior: "smooth", block: "start" });
        }

        function resetToClientHome() {
            document.getElementById("confirmation-section").classList.add("hidden");
            state.selectedService = null;
            document.getElementById("prestations").scrollIntoView({ behavior: "smooth" });
        }

        /**
         * =====================================================================
         *  ESPACE COIFFEUSE (ADMIN)
         * =====================================================================
         */
        function handleAdminLogin(event) {
            event.preventDefault();
            const input = document.getElementById("admin-pin-input");
            const errorMsg = document.getElementById("admin-pin-error");

            if (input.value === CONFIG.adminPin) {
                state.isAdminLoggedIn = true;
                errorMsg.classList.add("hidden");
                input.value = "";
                document.getElementById("admin-login-panel").classList.add("hidden");
                document.getElementById("admin-dashboard-panel").classList.remove("hidden");
                renderAdminDashboard();
                showToast("Bienvenue dans votre espace coiffeuse.");
            } else {
                errorMsg.classList.remove("hidden");
                input.select();
            }
        }

        function handleAdminLogout() {
            state.isAdminLoggedIn = false;
            document.getElementById("admin-dashboard-panel").classList.add("hidden");
            document.getElementById("admin-login-panel").classList.remove("hidden");
            showToast("Vous êtes déconnectée.");
        }

        function switchAdminTab(tab) {
            const aptTab = document.getElementById("admin-tab-appointments");
            const availTab = document.getElementById("admin-tab-availability");
            const aptBtn = document.getElementById("tab-appointments-btn");
            const availBtn = document.getElementById("tab-availability-btn");

            if (tab === "appointments") {
                aptTab.classList.remove("hidden");
                availTab.classList.add("hidden");
                aptBtn.className = "px-5 py-3 text-sm font-medium border-b-2 border-espresso text-espresso transition-colors";
                availBtn.className = "px-5 py-3 text-sm font-medium border-b-2 border-transparent text-stone hover:text-espresso transition-colors";
            } else {
                aptTab.classList.add("hidden");
                availTab.classList.remove("hidden");
                availBtn.className = "px-5 py-3 text-sm font-medium border-b-2 border-espresso text-espresso transition-colors";
                aptBtn.className = "px-5 py-3 text-sm font-medium border-b-2 border-transparent text-stone hover:text-espresso transition-colors";
            }
        }

        function renderAdminDashboard() {
            // Statistiques
            const upcoming = state.appointments.filter(a => a.status === "Confirmé").length;
            const done = state.appointments.filter(a => a.status === "Terminé").length;
            document.getElementById("stat-upcoming").textContent = upcoming;
            document.getElementById("stat-done").textContent = done;
            document.getElementById("stat-slots").textContent = state.activeSlots.length;
            document.getElementById("stat-blocked").textContent = state.blockedDates.length;

            // Tableau des rendez-vous triés par date et heure
            const tbody = document.getElementById("admin-appointments-body");
            const emptyState = document.getElementById("admin-empty-appointments");

            const sorted = [...state.appointments].sort((a, b) => {
                return (a.date + a.time).localeCompare(b.date + b.time);
            });

            if (sorted.length === 0) {
                tbody.innerHTML = "";
                emptyState.classList.remove("hidden");
            } else {
                emptyState.classList.add("hidden");
                tbody.innerHTML = sorted.map(apt => `
                    <tr class="hover:bg-cream/50 transition-colors">
                        <td class="py-4 px-5 whitespace-nowrap">
                            <p class="font-medium text-espresso">${formatDateFR(apt.date)}</p>
                            <p class="text-xs text-terracotta font-semibold">${apt.time}</p>
                        </td>
                        <td class="py-4 px-5">
                            <p class="font-medium text-espresso">${apt.clientName}</p>
                            <p class="text-xs text-stone">${apt.clientPhone || "—"} ${apt.clientEmail ? "• " + apt.clientEmail : ""}</p>
                        </td>
                        <td class="py-4 px-5">
                            <p class="text-espresso">${apt.serviceName}</p>
                            <p class="text-xs text-stone">${apt.servicePrice} €</p>
                        </td>
                        <td class="py-4 px-5">
                            <span class="inline-flex px-2.5 py-1 rounded-full text-xs font-medium ${
                                apt.status === "Terminé"
                                    ? "bg-emerald-50 text-emerald-700 border border-emerald-200"
                                    : "bg-sand text-espresso border border-espresso/10"
                            }">
                                ${apt.status}
                            </span>
                        </td>
                        <td class="py-4 px-5 text-right whitespace-nowrap space-x-1.5">
                            ${apt.status !== "Terminé" ? `
                                <button onclick="markAppointmentDone('${apt.id}')"
                                    class="px-3 py-1.5 rounded-full text-xs font-medium border border-emerald-200 text-emerald-700 hover:bg-emerald-50 transition-colors">
                                    Terminé
                                </button>
                            ` : ""}
                            <button onclick="deleteAppointment('${apt.id}')"
                                class="px-3 py-1.5 rounded-full text-xs font-medium border border-red-200 text-red-700 hover:bg-red-50 transition-colors">
                                Annuler
                            </button>
                        </td>
                    </tr>
                `).join("");
            }

            // Grille des créneaux horaires à activer/désactiver
            const toggleGrid = document.getElementById("admin-slots-toggle-grid");
            toggleGrid.innerHTML = CONFIG.allPossibleSlots.map(slot => {
                const isActive = state.activeSlots.includes(slot);
                return `
                    <button onclick="toggleSlotAvailability('${slot}')"
                        class="py-2.5 px-3 rounded-xl text-sm font-medium border transition-all ${
                            isActive
                                ? "bg-espresso text-cream border-espresso"
                                : "bg-cream text-stone border-espresso/10 line-through opacity-70 hover:opacity-100"
                        }">
                        ${slot}
                    </button>
                `;
            }).join("");

            // Liste des dates bloquées
            const blockedList = document.getElementById("admin-blocked-dates-list");
            if (state.blockedDates.length === 0) {
                blockedList.innerHTML = `<p class="text-xs text-stone italic">Aucun jour bloqué pour le moment.</p>`;
            } else {
                blockedList.innerHTML = [...state.blockedDates].sort().map(date => `
                    <span class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-sand text-espresso text-xs font-medium border border-espresso/10">
                        ${formatDateFR(date)}
                        <button onclick="removeBlockedDate('${date}')" class="text-stone hover:text-red-600 font-bold" title="Débloquer">×</button>
                    </span>
                `).join("");
            }
        }

        function markAppointmentDone(id) {
            const apt = state.appointments.find(a => a.id === id);
            if (apt) {
                apt.status = "Terminé";
                saveState();
                renderAdminDashboard();
                showToast("Rendez-vous marqué comme terminé.");
            }
        }

        function deleteAppointment(id) {
            state.appointments = state.appointments.filter(a => a.id !== id);
            saveState();
            renderAdminDashboard();
            showToast("Rendez-vous annulé. Le créneau est de nouveau libre.");
        }

        function toggleSlotAvailability(slot) {
            if (state.activeSlots.includes(slot)) {
                state.activeSlots = state.activeSlots.filter(s => s !== slot);
            } else {
                state.activeSlots.push(slot);
                state.activeSlots.sort();
            }
            saveState();
            renderAdminDashboard();
            showToast(`Créneau ${slot} mis à jour.`);
        }

        function addBlockedDate() {
            const input = document.getElementById("block-date-input");
            const date = input.value;
            if (!date) return;

            if (!state.blockedDates.includes(date)) {
                state.blockedDates.push(date);
                saveState();
                renderAdminDashboard();
                showToast(`Date du ${formatDateFR(date)} bloquée.`);
            }
            input.value = "";
        }

        function removeBlockedDate(date) {
            state.blockedDates = state.blockedDates.filter(d => d !== date);
            saveState();
            renderAdminDashboard();
            showToast(`Date du ${formatDateFR(date)} débloquée.`);
        }

        /**
         * Modal : Ajouter un rendez-vous manuel
         */
        function populateManualModalSelects() {
            const serviceSelect = document.getElementById("manual-service");
            serviceSelect.innerHTML = CONFIG.services.map(s => `<option value="${s.id}">${s.name} (${s.price} €)</option>`).join("");

            const timeSelect = document.getElementById("manual-time");
            timeSelect.innerHTML = CONFIG.allPossibleSlots.map(t => `<option value="${t}">${t}</option>`).join("");
        }

        function openManualBookingModal() {
            const tomorrow = new Date();
            tomorrow.setDate(tomorrow.getDate() + 1);
            document.getElementById("manual-date").value = tomorrow.toISOString().split("T")[0];
            document.getElementById("manual-modal").classList.remove("hidden");
        }

        function closeManualBookingModal() {
            document.getElementById("manual-modal").classList.add("hidden");
        }

        function handleManualBookingSubmit(event) {
            event.preventDefault();
            const serviceId = document.getElementById("manual-service").value;
            const service = CONFIG.services.find(s => s.id === serviceId);
            const date = document.getElementById("manual-date").value;
            const time = document.getElementById("manual-time").value;
            const clientName = document.getElementById("manual-name").value.trim();
            const clientPhone = document.getElementById("manual-phone").value.trim();
            const clientEmail = document.getElementById("manual-email").value.trim();

            state.appointments.push({
                id: "rdv_" + Date.now(),
                serviceId: service.id,
                serviceName: service.name,
                servicePrice: service.price,
                date,
                time,
                clientName,
                clientPhone,
                clientEmail,
                note: "Ajout manuel coiffeuse",
                status: "Confirmé",
                createdAt: new Date().toISOString()
            });

            saveState();
            closeManualBookingModal();
            renderAdminDashboard();
            showToast("Rendez-vous manuel ajouté à l'agenda.");
            event.target.reset();
        }

        /**
         * Utilitaires
         */
        function formatDateFR(isoDate) {
            if (!isoDate) return "";
            const [y, m, d] = isoDate.split("-");
            const dateObj = new Date(y, m - 1, d);
            return dateObj.toLocaleDateString("fr-FR", {
                weekday: "long",
                day: "numeric",
                month: "long",
                year: "numeric"
            });
        }

        function showToast(message, type = "success") {
            const container = document.getElementById("toast-container");
            const toast = document.createElement("div");
            toast.className = `pointer-events-auto px-4 py-3 rounded-xl text-xs sm:text-sm font-medium shadow-lg border fade-in ${
                type === "error"
                    ? "bg-red-50 text-red-800 border-red-200"
                    : "bg-espresso text-cream border-espresso"
            }`;
            toast.textContent = message;
            container.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = "0";
                toast.style.transition = "opacity 0.3s ease";
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }
    </script>
</body>
</html>
