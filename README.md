# https-tsukiworks.vercel.app
export default function TsukiWorksStudioSite() {
  const plans = [
    {
      name: "Stand",
      price: "2€ / mois",
      badge: "Découverte",
      features: [
        "Accès aux actualités TsukiWorks en +",
        "Aperçus de projets manga, webtoon et BD",
        "Petits bonus communautaires",
        "Soutien simple au studio",
      ],
      example: "Idéal pour suivre le studio et découvrir les coulisses à petit prix.",
    },
    {
      name: "Delux",
      price: "4€ / mois",
      badge: "Le plus populaire",
      features: [
        "Tout le contenu Stand",
        "Exemples exclusifs de planches et concepts",
        "Accès à davantage de contenus premium",
        "Avantages spéciaux pour les abonnés",
      ],
      example: "Parfait pour voir plus d’exemples concrets et soutenir davantage les créations.",
    },
    {
      name: "Premium",
      price: "6€ / mois",
      badge: "Support maximal",
      features: [
        "Tout le contenu Delux",
        "Contenus exclusifs avancés",
        "Accès prioritaire aux nouveautés TsukiWorks en +",
        "Meilleure formule pour les vrais soutiens du studio",
      ],
      example: "Le meilleur choix pour profiter au maximum des avantages et accompagner le studio chaque mois.",
    },
  ];

  const services = ["Manga", "Webtoon", "BD", "Anime"];

  const paymentMethods = ["Carte bancaire", "PayPal", "Stripe", "Paiement sécurisé en ligne"];

  return (
    <div className="min-h-screen bg-black text-white">
      <section className="relative overflow-hidden border-b border-white/10">
        <div className="absolute inset-0 bg-[radial-gradient(circle_at_top,rgba(255,255,255,0.1),transparent_35%)]" />
        <div className="mx-auto grid max-w-7xl grid-cols-1 items-center gap-10 px-6 py-16 md:px-10 lg:grid-cols-2 lg:py-24">
          <div className="space-y-6">
            <div className="inline-flex rounded-full border border-white/20 px-4 py-1 text-sm tracking-wide text-white/80">
              TsukiWorks Studio
            </div>
            <h1 className="text-4xl font-bold leading-tight md:text-6xl">
              Création de projets <span className="text-white/75">Manga, Webtoon, BD & Anime</span>
            </h1>
            <p className="max-w-2xl text-lg leading-8 text-white/75">
              Bienvenue sur le nouveau site de <strong>TsukiWorks Studio</strong>. Un univers créatif dédié à la
              création de projets visuels, d’histoires originales et d’œuvres inspirées par l’imaginaire manga et anime.
            </p>
            <div className="flex flex-wrap gap-3">
              <a href="#services" className="rounded-2xl bg-white px-6 py-3 font-semibold text-black shadow-lg transition hover:scale-[1.02]">
                Voir les créations
              </a>
              <a href="#abonnements" className="rounded-2xl border border-white/20 px-6 py-3 font-semibold text-white transition hover:bg-white/10">
                Découvrir TsukiWorks en +
              </a>
            </div>
          </div>

          <div className="flex justify-center lg:justify-end">
            <div className="w-full max-w-md rounded-[2rem] border border-white/10 bg-white/5 p-4 shadow-2xl backdrop-blur-sm">
              <img
                src="logo.png"
                alt="Logo TsukiWorks Studio"
                className="w-full rounded-[1.5rem] object-cover shadow-xl"
              />
            </div>
          </div>
        </div>
      </section>

      <section id="services" className="mx-auto max-w-7xl px-6 py-16 md:px-10">
        <div className="mb-8 space-y-3">
          <p className="text-sm uppercase tracking-[0.3em] text-white/50">Création Projet</p>
          <h2 className="text-3xl font-bold md:text-4xl">Ce que propose TsukiWorks Studio</h2>
          <p className="max-w-3xl text-white/70">
            TsukiWorks Studio développe des projets créatifs autour de plusieurs formats pour raconter des histoires fortes,
            visuelles et immersives.
          </p>
        </div>

        <div className="grid grid-cols-1 gap-5 md:grid-cols-2 xl:grid-cols-4">
          {services.map((service) => (
            <div key={service} className="rounded-3xl border border-white/10 bg-white/5 p-6 shadow-lg">
              <div className="mb-4 text-sm uppercase tracking-[0.25em] text-white/45">Projet</div>
              <h3 className="text-2xl font-semibold">{service}</h3>
              <p className="mt-3 text-white/65">
                Développement visuel, narration, identité artistique et univers original adaptés au format {service.toLowerCase()}.
              </p>
            </div>
          ))}
        </div>
      </section>

      <section id="abonnements" className="border-y border-white/10 bg-white/[0.03]">
        <div className="mx-auto max-w-7xl px-6 py-16 md:px-10">
          <div className="mb-10 space-y-3">
            <p className="text-sm uppercase tracking-[0.3em] text-white/50">TsukiWorks en +</p>
            <h2 className="text-3xl font-bold md:text-4xl">Abonnements mensuels</h2>
            <p className="max-w-3xl text-white/70">
              Un espace pour soutenir le studio chaque mois et recevoir des avantages exclusifs.
            </p>
          </div>

          <div className="grid grid-cols-1 gap-6 lg:grid-cols-3">
            {plans.map((plan) => (
              <div key={plan.name} className="rounded-[2rem] border border-white/10 bg-black/60 p-7 shadow-2xl">
                <div className="mb-4 inline-flex rounded-full border border-white/15 px-3 py-1 text-xs uppercase tracking-[0.25em] text-white/70">
                  {plan.badge}
                </div>
                <h3 className="text-2xl font-bold">{plan.name}</h3>
                <p className="mt-2 text-4xl font-bold">{plan.price}</p>
                <ul className="mt-6 space-y-3 text-white/75">
                  {plan.features.map((feature) => (
                    <li key={feature} className="rounded-2xl bg-white/5 px-4 py-3">
                      {feature}
                    </li>
                  ))}
                </ul>
                <div className="mt-6 rounded-2xl border border-white/10 bg-white/[0.04] p-4 text-sm leading-7 text-white/70">
                  <strong>Exemple d’utilité :</strong> {plan.example}
                </div>
                <button className="mt-6 w-full rounded-2xl bg-white px-5 py-3 font-semibold text-black transition hover:scale-[1.02]">
                  Choisir {plan.name}
                </button>
              </div>
            ))}
          </div>
        </div>
      </section>

      <section className="mx-auto max-w-7xl px-6 py-16 md:px-10">
        <div className="grid grid-cols-1 gap-8 lg:grid-cols-2">
          <div className="rounded-[2rem] border border-white/10 bg-white/5 p-8">
            <p className="text-sm uppercase tracking-[0.3em] text-white/50">Paiement</p>
            <h2 className="mt-3 text-3xl font-bold">Comment payer</h2>
            <p className="mt-4 text-white/70">
              Les abonnements de <strong>TsukiWorks en +</strong> peuvent être achetés par un moyen de paiement simple et sécurisé.
            </p>
            <div className="mt-6 flex flex-wrap gap-3">
              {paymentMethods.map((method) => (
                <span key={method} className="rounded-full border border-white/15 px-4 py-2 text-sm text-white/80">
                  {method}
                </span>
              ))}
            </div>
          </div>

          <div className="rounded-[2rem] border border-white/10 bg-white/5 p-8">
            <p className="text-sm uppercase tracking-[0.3em] text-white/50">Exemples d’avantages</p>
            <h2 className="mt-3 text-3xl font-bold">Pourquoi prendre un abonnement ?</h2>
            <div className="mt-6 space-y-4 text-white/75">
              <div className="rounded-2xl bg-white/5 p-4">Stand : suivre le studio, découvrir les nouveautés, soutenir le projet.</div>
              <div className="rounded-2xl bg-white/5 p-4">Delux : voir plus d’exemples, obtenir davantage de contenus exclusifs.</div>
              <div className="rounded-2xl bg-white/5 p-4">Premium : profiter de tous les avantages et soutenir TsukiWorks au maximum.</div>
            </div>
          </div>
        </div>
      </section>

      <footer className="border-t border-white/10 px-6 py-8 text-center text-sm text-white/50 md:px-10">
        © 2026 TsukiWorks Studio — Création de projets Manga, Webtoon, BD et Anime.
      </footer>
    </div>
  );
}
