=== Hou.la – Marketplace & Live Shopping for WooCommerce ===
Contributors: houla
Donate link: https://hou.la
Tags: woocommerce, product sync, order sync, marketplace, live shopping
Requires at least: 5.8
Tested up to: 6.8
Requires PHP: 7.4
Stable tag: 1.6.14
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html
WC requires at least: 7.0
WC tested up to: 9.0

Two-way WooCommerce product and order sync with the Hou.la marketplace and live shopping. Short links and QR codes included as a bonus.

== Description ==

Houla connects your WooCommerce store to [Hou.la](https://hou.la) - the social network, content-creation and **live-shopping marketplace**. Its core job is a **two-way sync**: your WooCommerce products appear on Hou.la (marketplace and live shopping) and stay in sync both ways, while orders placed on Hou.la flow back into WooCommerce with full stock management.

Sell your existing catalog during your lives and on the marketplace without recreating it - price, stock, photos and descriptions stay in sync everywhere in real time, from the WordPress admin you already use. As a **bonus**, every published post or product can also get a tracked short link and a QR code, with click and scan stats inside the editor.

No separate e-commerce setup required. No third-party checkout to configure. Connect your Hou.la account, and the plugin handles everything from link creation to order fulfillment.

= Short Links =

* A short URL is generated the moment a post, page, or custom post type is published
* Replaces the native WordPress shortlink - themes and sharing tools use your Hou.la link automatically
* One-click copy and QR code preview in the editor sidebar
* Per-post click count and scan statistics accessible from the admin
* `[wphoula]` shortcode to embed short links or QR code images anywhere in your content
* Compatible with posts, pages, WooCommerce products, and any custom post type registered with `public => true`

= QR Codes =

* A QR code is created alongside every short link - no extra step
* Preview and download the QR code image directly from the post editor
* Customizable colors based on your Hou.la template settings
* Embed QR codes in your content with the `[wphoula qrcode=1]` shortcode
* Ideal for print materials: flyers, business cards, packaging, event posters

= Link in Bio =

* Build a professional bio page at hou.la/your-name with all your links in one place
* Showcase your WordPress blog posts, landing pages, and products on a single page
* Fully customizable: avatar, colors, layout, link order
* Integrated analytics: see which links your audience clicks the most
* Works for content creators, influencers, freelancers, agencies, and online stores

= Click Analytics and Statistics =

* Track clicks, scans, and referrers per link
* View statistics in the WordPress admin - no need to leave your dashboard
* Dashboard widget with total click count and a list of your top-performing links
* Short link column added to the Posts and Pages list for a quick overview
* Identify your best-performing content and channels at a glance

= Social Commerce with WooCommerce =

Turn your bio page into a storefront and sell from social media without building a separate online shop:

* **Real-time product sync** - products are pushed to your bio page when created, updated, or deleted in WooCommerce
* **Complete catalog data** - name, prices, sale prices, images, gallery, categories, tags, SKU, weight, dimensions, stock, variations, and attributes
* **One-click batch sync** - push your entire WooCommerce catalog to Hou.la
* **Category filtering** - choose which product categories to display on your bio page
* **Automatic order creation** - purchases made on the bio page generate WooCommerce orders with billing, shipping, and line items
* **Stock management** - inventory is decremented on sale and restocked on refund
* **Refund handling** - automated refund processing triggered by Hou.la webhooks

Payments are processed through Stripe on Hou.la. No payment gateway configuration on your WordPress site, no PCI scope, no credit card data stored locally.

= Who Is This For? =

* **Bloggers and content creators** looking for a URL shortener with real analytics and a bio page to group all their links
* **Small businesses** that want to sell products on social media without building or maintaining an online store
* **WooCommerce store owners** who want to reach customers directly through Instagram, TikTok, X, or any platform with a single link
* **Marketers** who need tracked short links and printable QR codes for campaigns, flyers, and packaging
* **Agencies** managing link analytics and social storefronts across multiple client sites from one workspace

= Setup in Under a Minute =

1. Install and activate the plugin
2. Go to **WooCommerce > Hou.la** and click **Connect to Hou.la**
3. Authorize in the popup
4. Done. Short links are generated on publish. Products sync when they change.

= Security =

* **OAuth 2.0 + PKCE** - industry-standard authentication, no client secrets stored on your server
* **AES-256-CBC** - access tokens and refresh tokens are encrypted at rest using your WordPress salts
* **HMAC-SHA256** - every incoming webhook is verified against a per-site shared secret
* **CSRF protection** - state parameter validation on the OAuth flow

= Developer Friendly =

Customize behavior with WordPress filters:

`add_filter( 'wphoula_allowed_post_types', function( $types ) {
    // Exclude pages from automatic shortlink generation
    return array_diff( $types, array( 'page' ) );
} );`

The plugin follows WordPress coding standards, uses the REST API for webhook endpoints, and stores all data in standard `wp_options` and `wp_postmeta` tables.

= External Service Disclosure =

This plugin connects to the [Hou.la](https://hou.la) API at `api.hou.la` to provide short link generation, QR code creation, product synchronization, and order processing.

**No data is transmitted until you explicitly connect your Hou.la account.** The connection requires your active consent through an OAuth authorization flow.

When connected, the plugin sends:

* Post permalinks and titles (to generate short links)
* WooCommerce product data including name, description, prices, images, categories, tags, SKU, weight, dimensions, stock, variations, and attributes (to sync products)

The plugin receives:

* Short link URLs and QR code URLs
* Order data from purchases made on Hou.la bio pages (to create WooCommerce orders)
* Click, scan, and commerce statistics

Relevant policies:

* [Terms of Service](https://hou.la/conditions-generales-utilisation)
* [Privacy Policy](https://hou.la/politique-de-confidentialite)

= Resources =

* [Hou.la website](https://hou.la)
* [API documentation](https://hou.la/api-documentation)
* [Source code on GitHub](https://github.com/Hou-la/wp-houla)
* [Report a bug](https://github.com/Hou-la/wp-houla/issues)
* [Email support](mailto:hello@hou.la)

== Installation ==

= Automatic Installation =

1. In your WordPress admin, go to **Plugins > Add New**
2. Search for **Houla**
3. Click **Install Now**, then **Activate**

= Manual Installation =

1. Download the latest `.zip` from [GitHub Releases](https://github.com/Hou-la/wp-houla/releases)
2. Go to **Plugins > Add New > Upload Plugin**
3. Upload the zip file and click **Install Now**
4. Activate the plugin

= Connect Your Account =

1. After activation, go to **WooCommerce > Hou.la**
2. Click **Connect to Hou.la**
3. Authorize the application on the Hou.la consent screen
4. You are redirected back to WordPress. The Connection tab shows your workspace name and email.
5. (Optional) Switch to the **Sync** tab and click **Sync All Products Now** to push your full WooCommerce catalog.

Short links are generated automatically for every published post from this point forward.

== Frequently Asked Questions ==

= Does the plugin work without WooCommerce? =

Yes. Short links, QR codes, click statistics, and the link-in-bio page work on all public post types regardless of WooCommerce. The commerce features (product sync, order reception) require WooCommerce 7.0+.

= Do I need a paid Hou.la account? =

No. Hou.la is free, with no plans or subscriptions. Short links, QR codes, bio pages and the commerce features are all included. The only cost is a single 5% commission on marketplace sales.

= How is this different from Linktree or other link-in-bio tools? =

Hou.la is integrated directly into WordPress. Your links and products are generated from your actual content - no manual copy-pasting. WooCommerce products sync automatically, and orders come back into your store. Other tools require you to manage links manually and have no connection to your catalog or order system.

= Can I sell products without a WooCommerce store? =

No. The social commerce feature requires WooCommerce because orders are created as WooCommerce orders. However, short links, QR codes, analytics, and the bio page work without WooCommerce.

= How are payments handled? =

All payment processing happens on Hou.la through Stripe Connect. No credit card data flows through your WordPress site. Completed orders are sent to WooCommerce via a signed webhook.

= What happens to my short links if I deactivate the plugin? =

Short links remain active on Hou.la. Only the local metadata in your WordPress database is removed when you uninstall. Reactivating and reconnecting restores the integration.

= Can I regenerate a short link for a post? =

Yes. Open the post in the editor and click **Regenerate** in the Hou.la metabox. A new link and QR code are created. The previous link continues to work.

= Which post types get short links? =

All post types registered with `public => true`: posts, pages, WooCommerce products, and any custom post type. Use the `wphoula_allowed_post_types` filter to include or exclude specific types.

= Can I customize the QR code colors? =

Yes. QR codes use the colors defined in your Hou.la template. Set your preferred foreground and background colors in the Hou.la dashboard and every generated QR code will match your brand.

= Does the webhook work behind a CDN or reverse proxy? =

Yes, as long as the `X-Houla-Signature` HTTP header is forwarded to WordPress. Cloudflare, Nginx, Apache, and most hosting providers forward custom headers by default.

= Is the plugin translation-ready? =

Yes. The plugin ships with a complete `.pot` file and a French translation (`.po` and `.mo`). You can translate it into any language using Poedit, Loco Translate, or the WordPress.org translation platform.

= Where is the data stored? =

Plugin settings are stored in `wp_options` under the key `wphoula-options`. Per-post data (short link URL, link ID, QR code URL) is stored in `wp_postmeta`. Product sync data (Hou.la product ID, sync status, sync date) is also in `wp_postmeta`. All data is removed on uninstall.

= Where can I get support? =

Open an issue on the [GitHub repository](https://github.com/Hou-la/wp-houla/issues) or email [hello@hou.la](mailto:hello@hou.la).

== Screenshots ==

1. **Settings - Connection** - One-click OAuth connection to your Hou.la workspace with connected status, workspace name, and account email.
2. **Settings - Sync** - Product sync controls: enable automatic sync, view synced product count, last sync date, and launch batch synchronization.
3. **Settings - Orders** - Order statistics, webhook URL for configuration, and last order timestamp.
4. **Settings - Debug** - Debug logging toggle, API URL override for development, and system information.
5. **Post editor metabox** - Short link with copy button, QR code preview with download, and click/scan statistics for the current post.
6. **Product editor metabox** - Sync status, last sync date, commerce statistics (views, clicks, sales, revenue), and re-sync controls.
7. **Shortcode output** - QR code image rendered in post content using the `[wphoula qrcode=1]` shortcode.

== Changelog ==

= 1.6.14 =
* LES VARIANTES PORTENT LEUR VRAI NOM SUR HOU.LA. Un attribut global WooCommerce (Produits > Attributs) etait envoye avec le slug de son terme (« fondo-14x12cm-argento ») au lieu de son nom (« Argento ») : il s'affichait tel quel dans la fiche, la liste des variantes et le panier. Le nom de l'attribut est aussi celui saisi dans WooCommerce (« Fondo »).
* Fiche simple : un attribut global visible envoyait les numeros de ses termes au lieu de leurs noms.
* Apres la mise a jour, relancez la synchronisation de vos produits pour corriger les variantes deja importees.

= 1.6.13 =
* SECURITE : LA CONNEXION A HOU.LA EST LIEE A L'ESPACE QUE VOUS AVEZ CHOISI. Si les secrets de votre site etaient voles, ils ne donneraient plus acces qu'a cet espace, et plus a tous les espaces de votre compte Hou.la.
* Pour changer d'espace, deconnectez-vous puis reconnectez-vous en choisissant l'espace sur Hou.la. Le bouton « Changer d'espace » l'explique desormais par un message clair.
* La repartition des categories vers un autre espace ne peut plus creer de nouvelle cle : un message l'explique. Les cles deja creees continuent de fonctionner.

= 1.6.12 =
* REMBOURSEZ VOTRE CLIENTE DEPUIS WOOCOMMERCE, COMME AVEC STRIPE OU PAYPAL. Une commande Hou.la affiche maintenant le bouton « Rembourser X € via Hou.la Pay ». Il rend VRAIMENT l'argent a votre cliente, sur la carte avec laquelle elle a paye sur Hou.la, exactement comme un remboursement fait dans le studio Hou.la (notification a votre cliente, historique de la commande Hou.la).
* Remboursement total, partiel, ou article par article : saisissez les quantites ou les montants comme d'habitude dans WooCommerce. La case « Remettre en stock » reste geree par WooCommerce, et se synchronise avec Hou.la comme tout changement de stock.
* Si Hou.la refuse le remboursement (montant superieur a ce qui reste a rembourser, commande deja remboursee, refus de Stripe...), WooCommerce affiche la raison en francais et n'enregistre rien.
* Si Hou.la ne repond pas a temps, le message vous demande de ne pas recommencer : le remboursement a peut-etre ete fait, et il apparaitra de lui-meme dans la commande des qu'il sera confirme. Un second remboursement de la commande est bloque pendant 15 minutes, ou jusqu'a cette confirmation.
* Hou.la Pay n'est jamais propose comme moyen de paiement sur votre site : il sert uniquement a rembourser les commandes Hou.la.
* Le compte Hou.la relie a la boutique doit etre le proprietaire de l'espace, ou avoir le droit « Remboursements ».
* Le bouton « Rembourser manuellement » ne rend toujours rien a votre cliente : l'encart de la commande vous oriente vers « Rembourser via Hou.la Pay ».

= 1.6.11 =
* LE POIDS DE CHAQUE VARIATION EST ENVOYE A HOU.LA. Jusqu'ici, seul le poids de la fiche produit etait envoye : quand une meme fiche regroupait des variations de poids differents (un t-shirt, un sweat et un mug, par exemple), toutes etaient pesees au poids de la fiche, et les frais de port calcules sur ce poids. Le poids saisi sur une variation dans WooCommerce est maintenant envoye a Hou.la, converti comme celui de la fiche (grammes, livres et onces deviennent des kilogrammes).
* Une variation sans poids propre garde le poids de la fiche produit, comme dans WooCommerce. Si vous effacez le poids d'une variation, elle reprend le poids de la fiche.
* Modifier le poids d'une seule variation suffit a mettre la fiche a jour sur Hou.la, sans relancer de synchronisation complete.
* UN REMBOURSEMENT SAISI DANS WOOCOMMERCE NE REND PAS D'ARGENT A VOTRE CLIENTE, ET L'EXTENSION VOUS LE DIT. Une commande Hou.la a ete payee sur Hou.la : le bouton « Rembourser manuellement » de WooCommerce ne rend rien. La commande affiche maintenant un encart, avec le bouton « Rembourser dans le studio Hou.la », et chaque remboursement saisi ici ajoute une note qui vous le rappelle.
* Un remboursement saisi dans WooCommerce, ou une commande passee a « Remboursee », n'indique plus « remboursee » sur Hou.la : votre cliente ne lit plus « remboursee » sans avoir rien recu. Il est garde dans l'historique de la commande Hou.la. La remise en stock reste geree par WooCommerce, et se synchronise avec Hou.la comme tout changement de stock.
* Seul un compte qui gere les commandes WooCommerce voit l'encart et transmet le remboursement a Hou.la.
* Un remboursement fait depuis Hou.la n'est plus renvoye a Hou.la par WooCommerce, et ne remet plus en stock des articles que vous aviez choisi de ne pas remettre en vente.

= 1.6.10 =
* LES COMMANDES HOU.LA PEUVENT ETRE RATTACHEES AU COMPTE DE VOS CLIENTES DEJA INSCRITES. Jusqu'ici, toute commande venue de Hou.la arrivait en commande « Invite » : elle n'apparaissait pas dans l'espace « Mon compte » de votre cliente, et la liste Clients de WooCommerce affichait une autre fiche, ou remplacait son nom par celui de la commande Hou.la. Un nouveau reglage, dans l'onglet Commandes, rattache la commande au compte client qui a le meme e-mail (sans tenir compte des majuscules ni des espaces). Il est desactive par defaut.
* Ce reglage comporte un risque, explique a cote de la case : WooCommerce ne verifie pas l'e-mail d'un compte. Une personne peut s'inscrire avec l'e-mail d'une autre (elle est connectee aussitot), changer l'e-mail de son compte sans confirmation, ou passer par une extension de connexion sociale, et verrait alors dans « Mon compte » les commandes rattachees. Quand il est active, une commande n'est rattachee qu'a un simple compte client (jamais administrateur, gestionnaire, redacteur ou abonne), ouvert avant la commande, et dont l'e-mail n'a pas ete modifie depuis l'installation de cette version. Si l'e-mail d'une commande rattachee change, elle redevient une commande invitee. Le profil de votre cliente n'est jamais modifie.
* Nouvelle acheteuse : aucun compte n'est cree et aucun e-mail de mot de passe n'est envoye, comme avant. Un autre reglage permet de creer un compte client pour les nouvelles acheteuses Hou.la ; WooCommerce leur envoie alors son e-mail de bienvenue. Il est desactive par defaut.

= 1.6.9 =
* LES PRODUITS QUE VOUS AVEZ SUPPRIMES SUR HOU.LA SONT SIGNALES. Hou.la ne remet plus en ligne un produit que vous avez supprime depuis Hou.la. Jusqu'ici, le module le comptait quand meme comme « synchronise » et affichait un succes : rien ne se passait, sans explication. L'onglet Synchronisation affiche maintenant « N produits ont ete supprimes par vous sur Hou.la et ne sont plus synchronises », avec un bouton « Les remettre sur Hou.la ». Apres confirmation, il renvoie ces produits, seulement ceux de vos categories ou produits choisis.
* UNE VENTE SUR HOU.LA NE RETIRE PLUS QU'UNE SEULE UNITE DU STOCK. Une commande payee sur Hou.la, pendant un live par exemple, retirait le stock deux fois dans WooCommerce (une fois par le module, une fois par WooCommerce au passage « En cours »), et le module renvoyait ce stock faux a Hou.la. Le stock est maintenant retire une seule fois, avec la comptabilite de WooCommerce.
* Panier ouvert (live) : un article ajoute au panier retire bien son stock, et la cloture du panier ne le retire pas une deuxieme fois. Une commande annulee rend exactement ce qui a ete retire. Un remboursement Hou.la remet en stock les articles que Hou.la remet en vente. Une commande annulee ou remboursee ne reprend plus de stock si Hou.la renvoie sa commande, et deux envois simultanes de la meme commande ne retirent plus le stock deux fois. Un meme remboursement recu deux fois n'est enregistre qu'une fois.
* Le stock de chaque variation (taille, couleur) est envoye a Hou.la des qu'il change dans WooCommerce. Avant, seule la synchronisation complete le mettait a jour.
* Un reglage enregistre pendant une longue synchronisation (le filtre de categories par exemple) n'est plus annule a la fin de cette synchronisation.
* Rappel des corrections de la 1.6.7 publiee le 8 novembre, que les boutiques deja en 1.6.7 n'avaient pas recues : le filtre par categories decide des produits en vente sur Hou.la (un produit qui sort du filtre passe hors ligne, sans etre supprime), les poids en grammes, livres ou onces sont convertis (75 g ne devient plus 75 kg), et des produits peuvent etre choisis un par un.

= 1.6.7 =
* PLUS DE FAUSSE « NOUVELLE COMMANDE » QUAND UN PANIER OUVERT EXPIRE. A l'expiration d'un panier ouvert, Hou.la passe la commande a « En cours » ; l'application WooCommerce prenait ce passage pour une vente neuve et faisait sonner le telephone, alors que la commande etait deja dans votre boutique depuis l'ouverture du panier. Ce passage ne declenche plus de notification. Une commande arrivee directement « En cours » vous est toujours annoncee.

= 1.6.6 =
* UN PRODUIT MIS A LA CORBEILLE OU SUPPRIME DANS WOOCOMMERCE QUITTE AUSSI HOU.LA. Quand le lien entre un produit et sa fiche Hou.la etait perime (fiche recreee lors d'une synchronisation complete), la suppression partait vers une fiche qui n'existait plus et echouait : le produit restait en vente sur Hou.la. Le module retrouve maintenant la fiche par l'identifiant WooCommerce du produit, et remet le lien a jour a chaque synchronisation.
* La corbeille et la suppression definitive sont prises en compte quel que soit le chemin : liste des produits, fiche produit, WP-CLI, API REST ou autre extension. Avant, seules les suppressions faites par WooCommerce lui-meme etaient vues.

= 1.6.5 =
* UN PRODUIT DEJA SUR HOU.LA RESTE A JOUR, MEME S'IL CHANGE DE CATEGORIE. Avec un filtre de categories actif, un produit deplace vers une categorie non cochee n'etait plus synchronise : il restait en vente sur Hou.la avec son ancien titre, son ancien prix et son ancienne description. Le filtre decide maintenant des produits qui ENTRENT sur Hou.la ; ceux qui y sont deja suivent toutes vos modifications. Les sous-categories d'une categorie cochee sont aussi prises en compte.
* Le bouton « Re-synchroniser » de la fiche produit envoie toujours le produit, quels que soient le filtre de categories et la synchronisation automatique. En cas d'echec, il affiche l'erreur au lieu d'un faux succes.
* Dupliquer un produit ne recopie plus son lien Hou.la ni son lien court : la copie pointait vers la fiche et la page du produit d'origine. Pour une copie faite avant cette version, cliquez sur « Regenerer » dans l'encart du lien court.

= 1.6.4 =
* FIN DES FAUSSES « NOUVELLES COMMANDES » DANS L'APP WOOCOMMERCE. Depuis WooCommerce 10.7, la boutique annonce une nouvelle commande des qu'une commande passe d'un statut qu'elle ne connait pas a « Terminee ». Le passage « En cours de livraison (Hou.la) » vers « Terminee », a la livraison, faisait donc sonner le telephone de la vendeuse pour une commande vieille de plusieurs semaines. Une commande qui entre en livraison, ou qui en sort, est desormais consideree comme deja annoncee. La cloture d'un panier ouvert continue de sonner.
* L'e-mail « Votre commande est en cours de livraison » ne part plus qu'une fois par colis. Chaque nouvel envoi du meme statut par Hou.la en declenchait un de plus : jusqu'a six e-mails identiques pour une seule commande. Un nouveau numero de suivi (nouvelle etiquette) declenche toujours un nouvel e-mail.
* Hou.la distingue desormais « en cours de retour » (le colis roule encore) de « retourne » (le colis est chez le vendeur). Les deux phases s'affichent dans WooCommerce en « Retour expediteur (Hou.la) ».

= 1.6.3 =
* NOUVEAU STATUT DE COMMANDE « Retour expediteur (Hou.la) ». Un colis refuse ou non retire repart chez le vendeur, et le transporteur emet alors un scan de LIVRAISON sur cette remise : la commande basculait donc en « livree » et l'acheteuse etait prevenue qu'elle avait recu un colis qu'elle n'a jamais eu. MISE A JOUR NECESSAIRE : Hou.la remonte deja ce statut, et une boutique qui ne le connait pas retombe sur « En attente de paiement » pour une commande pourtant payee.
* Un statut d'expedition n'est plus remonte vers Hou.la sans transporteur ni numero de suivi. Une commande passee en « En cours de livraison » dans WooCommerce sans envoi reel apparaissait « expediee » cote acheteuse et sortait de la file « a expedier » de la vendeuse.
* Meme regle appliquee a la resynchronisation manuelle d'une commande.
* Le plugin detecte desormais les nouvelles versions et propose la mise a jour directement depuis l'ecran Extensions de WordPress.

= 1.6.2 =
* Order titles now read "(Workspace) First Last" — the buyer's Hou.la pseudo is prefixed to the billing name, so during a live you can tell at a glance who paid for what while still holding the customer's legal identity. The shipping address is deliberately left untouched: it feeds the carrier label, and a pickup point releases a parcel against ID. Disable with the `wphoula_prefix_billing_name_with_pseudo` filter
* Re-syncing an order no longer stacks the prefix

= 1.6.1 =
* Rate limiting no longer marks healthy orders as failed. "Resync all orders" sends one request per order; when Hou.la answered HTTP 429 the plugin recorded each one as a permanent failure, turning the "Failed" counter red for orders that were perfectly fine. The plugin now honours `Retry-After`, retries once, flags the order as pending rather than failed, stops the batch instead of hammering, and reports how many orders remain to retry
* Orders sitting in the WooCommerce trash are no longer treated as existing, so a resync recreates a visible order instead of silently updating a trashed one

= 1.6.0 =
* Fixed "Recover orders from Hou.la" failing with `cURL error 28: Operation timed out` — the recovery now runs as a background job on Hou.la and the button answers instantly instead of holding the connection open while every order is re-pushed one by one
* The button reports how many orders were queued and refreshes the sync counters as they arrive
* Orders deleted on Hou.la are no longer re-created in WooCommerce by a resync

= 1.5.9 =
* Security & code hardening for the WordPress.org release: capability checks added to every AJAX handler, input unslashing/escaping on request data, and removal of an unauthenticated background-sync entry point
* Order & buyer identity: WooCommerce orders created from Hou.la now carry the buyer's Hou.la workspace identity (display name, @handle, avatar) and are attributed to a clean "Hou.la" origin
* Open-cart preservation: re-payments and shipping top-ups on live / open-cart orders no longer close the cart prematurely
* Shipping: point-relais (pickup point) support via Sendcloud, plus a new "En cours de livraison (Hou.la)" order status with tracking email and a fixed shipping-label widget authentication flow
* Robustness & branding fixes across the admin UI (logo, error handling)

= 1.5.3 - 2026-07-20 =
* Buyer identity on WooCommerce orders and "Hou.la" origin labelling
* Early open-cart preservation and status-concordance improvements
* Sendcloud point-relais shipping and the "En cours de livraison (Hou.la)" status with tracking email
* Shipping-label widget authentication fix and general robustness/logo polish
(rolls up the 1.5.3 through 1.5.8 maintenance releases)

= 1.5.2 - 2026-07-03 =
* Repositioned around the core: two-way WooCommerce <-> Hou.la product & order sync for the marketplace and live shopping (short links & QR codes are a bonus)
* Moved the repository to the Hou-la GitHub organization

= 1.5.0 - 2026-05-30 =
* Version alignment and stability improvements
* Tested with WordPress 6.7 and WooCommerce 9.0

= 1.3.0 - 2026-03-15 =
* Full WooCommerce sync: API ecommerce endpoints now functional (product CRUD, batch sync, stock updates)
* Ecommerce connection registration: webhook URL and secret are automatically sent to Hou.la on first sync
* Order webhook dispatch: Hou.la pushes order.paid and order.refunded events to WooCommerce when bio page purchases complete
* Category filtering: limit product sync to specific WooCommerce categories via the Sync tab
* Development mode: configurable API URL in the Debug tab for local/staging testing (ngrok, local IP, etc.)
* Connection status tracking: products synced count, orders pushed count, last sync/push timestamps

= 1.2.4 - 2026-02-23 =
* Fix QR code: fetch real PNG image from API instead of storing a redirect URL
* QR code uses the user's default template colors when available
* Fix metabox title icon vertical alignment (icon + text centered)
* Fix spinner positioning (absolute, no longer floats awkwardly)
* Use esc_attr for data URL img src (esc_url strips data: protocol)
* Add download="qrcode.png" attribute to QR download button

= 1.2.3 - 2026-02-23 =
* Fix critical bug: API endpoint was /links (404) instead of /link
* Fix QR code URL: use flashUrl from API response
* Improved error logging with verbose API response details

= 1.2.2 - 2026-02-23 =
* Fix shortlink metabox missing on WooCommerce products
* Add transition_post_status hook for Gutenberg compatibility
* Add woocommerce_new_product / woocommerce_update_product hooks
* Improved debug logging

= 1.2.1 - 2026-02-23 =
* Fix tabs not working when plugin is under WooCommerce Marketing menu
* Default post types now limited to Articles, Pages, and Products (instead of all public types)
* Add `woocommerce-marketing_page_wp-houla` to recognized admin page hooks

= 1.2.0 - 2026-02-23 =
* Dashboard widget with link stats, click count, and top 5 links
* Short link column in Posts and Pages admin lists
* Fix shortlink API call (use correct field name for URL)
* Automatic WordPress source tracking on created links

= 1.0.0 - 2025-01-15 =
* OAuth 2.0 + PKCE authentication with Hou.la
* Automatic short link generation for all public post types
* QR code generation with in-editor preview and download
* `[wphoula]` shortcode supporting link and QR code display modes
* WooCommerce product synchronization (automatic, manual, and batch)
* Webhook endpoint for order reception and refund processing
* HMAC-SHA256 signature verification on all incoming webhooks
* AES-256-CBC encryption of OAuth tokens at rest
* Settings page with Connection, Sync, Orders, and Debug tabs
* Post editor metabox with short link, QR code, and statistics
* Product editor metabox with sync controls and commerce stats
* Complete French translation (fr_FR)

== Upgrade Notice ==

= 1.3.0 =
WooCommerce sync is now fully functional. Products sync to Hou.la bio pages, orders flow back to WooCommerce. Category filtering and development mode added.

= 1.2.4 =
QR codes now display correctly with real PNG images from the API using your preferred template colors.

= 1.2.3 =
Critical fix: short link generation was failing with a 404 error.

= 1.2.2 =
Shortlink metabox now appears on WooCommerce products.

= 1.2.1 =
Fix tabs and default post types selection.

= 1.2.0 =
Dashboard widget and short link column in post lists.

= 1.0.0 =
First stable release. Install the plugin, connect your Hou.la account, and every published post gets a short link and QR code automatically.
