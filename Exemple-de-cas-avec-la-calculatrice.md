## Objectif
* Comprendre comment invoquer un agent spécifique dans le chat Copilot.
* Apprendre à formuler un "prompt" (requête) efficace.
* Ajouter et completer les opérations logarithmiques dans nôtre calculatrice.

---

## Étape 1 : Préparation de l'environnement

1. Ouvrez la solution `Calculatrice_Scientifique.slnx` dans votre IDE (Visual Studio ou VS Code).
2. Ouvrez le fichier où se trouve la logique métier de votre calculatrice, par exemple `CalculatorEngine.cs`.
3. Ouvrez le panneau **GitHub Copilot Chat**.

> ** Note :** Grâce aux configurations présentes dans `.github/agents/csharp-expert.md`, Copilot connaît déjà nos conventions de nommage, notre gestion des exceptions et nos standards de documentation.

---

## Étape 2 : Solliciter l'Agent avec le bon Prompt

Dans la fenêtre de chat Copilot, nous allons explicitement demander l'aide de notre agent expert. Utilisez le symbole `@` pour cibler votre espace de travail et mentionner le contexte de l'agent si votre IDE le permet, ou formulez simplement votre demande de manière précise.

**Copiez-collez le prompt suivant dans le chat Copilot :**

> *"Agis en tant qu'Agent C# Expert. Je dois ajouter les opérations logarithmiques à notre calculatrice. Génère deux méthodes : une pour le logarithme décimal (Log10) et une pour le logarithme népérien (Ln). Assure-toi de :*
> *1. Gérer les cas d'erreur mathématiques (les valeurs inférieures ou égales à zéro doivent lever une `ArgumentOutOfRangeException` avec un message clair).*
> *2. Utiliser la classe `Math` native de C#.*
> *3. Ajouter des commentaires XML (`///`) pour documenter les méthodes selon nos standards."*

---

## Étape 3 : Analyse et intégration de la réponse

L'Agent C# Expert va analyser votre demande et vous modifiez le code automatiquement en vous demandant la confirmation de modifier le code.
<img width="529" height="686" alt="1774236028064-6026fbf1-f4f6-413d-9c0a-23c8431031d1(2)" src="https://github.com/user-attachments/assets/24d3406f-67ce-4141-b0f5-f2e399d5903a" />
)


L'Agent C# Expert va analyser votre demande et vous proposer un bloc de code similaire à celui-ci :
```csharp
/// <summary>
/// Computes the base-10 logarithm of <paramref name="value"/>.
/// </summary>
/// <param name="value">Input value. Must be &gt; 0.</param>
/// <returns>Base-10 logarithm of <paramref name="value"/>.</returns>
/// <exception cref="ArgumentOutOfRangeException">Thrown when <paramref name="value"/> is less than or equal to zero.</exception>
public double Log10(double value)
{
    if (!(value > 0))
        throw new ArgumentOutOfRangeException(nameof(value), value, "Log10 is undefined for values less than or equal to zero.");

    return Math.Log10(value);
}

/// <summary>
/// Computes the natural (base-e) logarithm of <paramref name="value"/>.
/// </summary>
/// <param name="value">Input value. Must be &gt; 0.</param>
/// <returns>Natural logarithm of <paramref name="value"/>.</returns>
/// <exception cref="ArgumentOutOfRangeException">Thrown when <paramref name="value"/> is less than or equal to zero.</exception>
public double Ln(double value)
{
    if (!(value > 0))
        throw new ArgumentOutOfRangeException(nameof(value), value, "Ln is undefined for values less than or equal to zero.");

    return Math.Log(value);
}

private static double DegreesToRadians(double deg) => deg * Math.PI / 180.0;