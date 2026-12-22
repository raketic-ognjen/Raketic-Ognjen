## 🌐 Socials

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ognjen-raketic/)
[![ORCID](https://img.shields.io/badge/ORCID-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0000-0002-3650-656X)
[![Twitter](https://img.shields.io/badge/Twitter-%231DA1F2.svg?logo=twitter&logoColor=white)](https://twitter.com/Ognjen_MCF)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/ognjenr23)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:ognjen.raketic@gmail.com)

[![activity graph](https://github-readme-activity-graph.vercel.app/graph?username=raketic-ognjen&theme=github-dark-dimmed&custom_title=Ognjen's%20Activity%20Graph&hide_border=true)](https://github.com/raketic-ognjen)

```py
def bio(relation: str = "academic") -> dict:
    nicknames = {
        "family": "Ogi",
        "close_friend": "Serafim",
        "colleague": "Raketa",
    }
    return {
        "name": "Ognjen Raketić",
        "handle": nicknames.get(relation, "Ognjen Raketić"),
        "location": "Vrbas, Serbia (open to relocating to DE / AT / BE)",
        "status": "Open to PhD / Research Associate positions (Quant Finance, OR, Stochastics)",
        "network": "Working Group Member — COST Action CA24104 (STOCHASTICA)",
        "education": [
            "M.Sc. in Computational Finance, RAF Union University (2023–2026) — Full Merit Scholarship",
            "M.Eng. in Engineering Management, FTN Univ. of Novi Sad (2019–2020) — Valedictorian",
            "B.Sc. in Engineering Management, Univ. Union – Nikola Tesla (2015–2019)",
        ],
        "current_role": "Independent Researcher (prev. CTO / Technical Director)",
        "orcid": "0000-0002-3650-656X",
    }


def family() -> dict:
    return {
        "wife": {"name": "Irena", "since": 2016},
        "kids": [
            {"name": "Srđa", "since": 2021},
            {"name": "Niko", "since": 2024},
        ],
    }


def research_and_projects() -> dict:
    return {
        "accepted_ieee_tr": (
            "Predictive Risk Evaluation and Anomaly Detection in Evolving Environments: "
            "A Hawkes–Merton Stochastic Kernel for Near-Microsecond Asset Protection "
            "(with Prof. E. Zio, IEEE Trans. Reliability, MS TR-2026-1244)"
        ),
        "under_review_ress": (
            "An Endogenous Hawkes–Merton Degradation Framework for Rolling Element Bearings "
            "(with Prof. P. Do & Prof. E. Zio)"
        ),
        "in_preparation": (
            "Condition-Based Maintenance under Small-Sample Epistemic Ambiguity "
            "and Operating-Regime Shifts (WP1–WP3, IMDP + credal sets)"
        ),
        "open_source": {
            "stochastic-finance-numerics": "Python — PDE/MC pricing, Hawkes contagion, CPPI, credal bounds & IMDP",
            "utility-lab-r": "R (>=4.1) — vNM utility, Arrow–Pratt risk aversion, certainty equivalents & crash risk",
        },
    }


def experience() -> list[dict]:
    return [
       {
            "position": "Technical Director / CTO (Maintenance & Energetics)",
            "company": "Vital a.d.",
            "focus": ["C-Level Management", "Leadership", "Coaching", "Reliability Engineering"],
            "location": "Vrbas, Serbia",
            "years": "2015–2025",
        },
    ]


def technical_background(masters_degrees: tuple[str, ...]) -> dict:
    if len(masters_degrees) == 2:  # M.Eng. * M.Sc. == Engineer**2
        return {
            "profile": "Quantitative Risk Researcher & Industrial Engineer",
            "stack": ["Python", "C++20", "R (>=4.1)", "SQL", "Linux", "Git", "Docker", "LaTeX"],
            "methods": [
                "Hawkes–Merton Jump-Diffusion",
                "Imprecise MDPs & Credal Sets",
                "Stochastic Optimal Control",
                "CVaR95 / Tail-Risk Modeling",
            ],
        }
    return {}


def fields_of_interest() -> dict:
    return {
        "alpha": "Quantitative Risk & Stochastic Analytics",
        "beta": "Decision Strategy under Ambiguity",
        "gamma": "Reliability & Predictive Maintenance",
        "research": "Uncertainty Quantification & Point Processes",
        "readings": "Stochastic Modeling & Operations Research",
        "projects": "Bridging Microsecond Telemetry with Optimal Control",
    }


def hobbies() -> dict:
    return {
        "recovery": "Hiking",
        "reading": "Books",
        "training": ["Gym", "Long walks"],
        "storytelling": ["Writing haiku poetry", "Bedtime stories for my kids", "Wines & gastronomy"],
        "academics": "Writing scientific papers",
        "sport": "Handball",
        "travel": "Across the globe",
    }
```

### 📌 Featured Repositories
* **[`stochastic-finance-numerics`](https://github.com/raketic-ognjen/stochastic-finance-numerics)** — Unit-tested 5-module Python library for PDE/MC option pricing, tail moments, Hawkes contagion, CPPI, credal bounds, and IMDP value iteration.
* **[`utility-lab-r`](https://github.com/raketic-ognjen/utility-lab-r)** — Self-contained R framework (≥4.1) for vNM utility functions, Arrow–Pratt risk aversion, certainty equivalents, and mean-variance breakdown under crash risk.
