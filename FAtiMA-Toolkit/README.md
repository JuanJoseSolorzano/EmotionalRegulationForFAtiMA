# Emotion Regulation for FAtiMA Toolkit

A C# library that integrates **James Gross's process model of emotion regulation** into the [FAtiMA (FearNot Affective Mind Architecture)](https://github.com/GAIPS/FAtiMA-Toolkit) agent framework. The system uses the **Big Five (OCEAN)** personality model combined with **fuzzy logic** to determine which emotion regulation strategies an intelligent agent should apply in response to emotionally-charged situations.

## How to usage

Copy one of the EmotionalRegulation folder and add it into the `FAtiMA-Toolkit/Assets/` folder.

## Overview

When an FAtiMA agent faces a decision that could trigger negative emotions, this module:

1. Evaluates the agent's **Big Five personality traits** (Openness, Conscientiousness, Extraversion, Agreeableness, Neuroticism) using fuzzy logic
2. Derives which of Gross's **five emotion regulation strategies** are strongly applicable based on that personality profile
3. Applies the appropriate strategy to **regulate the agent's emotional response** before the decision is executed

### Emotion Regulation Strategies (Gross Model)

| Strategy | Description |
|---|---|
| **Situation Selection** | Avoid or approach situations likely to trigger unwanted emotions |
| **Situation Modification** | Change aspects of the current situation to alter its emotional impact |
| **Attentional Deployment** | Redirect attention toward or away from emotional stimuli |
| **Cognitive Change** | Reinterpret the meaning of a situation (reappraisal) |
| **Response Modulation** | Directly influence emotional response tendencies after they arise |

## Architecture

```
Assets/EmotionalRegulation/
├── EmotionRegulationVersion_05/     # Latest library version (.NET Standard 2.0)
│   ├── BigFiveModel/
│   │   ├── BigFiveModel.cs          # Fuzzy logic engine: personality → strategies
│   │   ├── Personality.cs           # Personality trait aggregator
│   │   └── PersonalityDTO.cs        # Data transfer object for traits
│   ├── EmotionRegulationModel/
│   │   ├── EmotionRegulationModel.cs # Strategy implementation engine
│   │   └── LoadingEmotionalRegulation.cs # Pre-regulation data validation
│   └── Components/
│       ├── BaseAgent.cs             # Agent wrapper with regulation capabilities
│       ├── ActionsforEvent.cs       # Maps actions to emotional events
│       └── RequiredData.cs          # Configuration for regulation rules
├── EmotionRegulationAsset/          # Simulation & testing tool (.NET 5.0)
│   ├── EmotionRegulationAsset.cs    # Main regulation asset
│   ├── PersonalityTraits.cs         # Personality definition & fuzzy plotting
│   └── Program.cs                   # Simulation runner with ScottPlot/SL
└── EmotionRegulationVersion_0X/     # Earlier iterative versions (v00-v04)
```

### How It Works

```
Big Five Traits (OCEAN)
        │
        ▼
┌───────────────────────┐
│   Fuzzy Logic Engine   │  ← BigFiveModel
│  (FLS library rules)   │
└───────┬───────────────┘
        │
        ▼
┌───────────────────────┐
│  Dominant Personality  │  ← e.g., "Conscientiousness"
│  + Strategy Metrics    │  ← e.g., SituationSelection=Strongly
└───────┬───────────────┘
        │
        ▼
┌───────────────────────┐
│ EmotionRegulationModel │  ← Applies strategies in priority order
│  (Gross's 5 strategies)│
└───────┬───────────────┘
        │
        ▼
   Regulated Action
   (modified or alternative)
```

## Dependencies

### Core Library (v05)
- **Target Framework:** .NET Standard 2.0
- [FLS](https://www.nuget.org/packages/FLS) - Fuzzy Logic System
- FAtiMA Toolkit components:
  - `AutobiographicMemory`
  - `WellFormedNames`
  - `EmotionalAppraisal`
  - `EmotionalDecisionMaking`
  - `IntegratedAuthoringTool`
  - `RolePlayCharacter`

### Simulation Tool
- **Target Framework:** .NET 5.0
- [ScottPlot](https://scottplot.net/) (v4.1.31) - Data visualization
- [SpreadsheetLight](https://www.nuget.org/packages/SpreadsheetLight) (v3.5.0) - Excel export

## Usage

```csharp
using EmotionRegulation.BigFiveModel;
using EmotionRegulation.Components;

// Define agent personality (scores 0-100)
var personality = new PersonalityDTO
{
    Openness = 70,
    Conscientiousness = 85,
    Extraversion = 40,
    Agreeableness = 60,
    Neuroticism = 30
};

// Configure regulation data
var requiredData = new RequiredData
{
    EventsToAvoid = /* events that trigger negative emotions */,
    ActionsForEvent = /* alternative actions for each event */,
    EventsToReappraisal = /* events eligible for cognitive change */,
    IAT_FAtiMA = /* IntegratedAuthoringTool asset */
};

// Create agent with regulation capabilities
var agent = new BaseAgent(fatimaCharacter, personality, requiredData);

// Before executing a decision, check if regulation is needed
var regulatedAction = agent.Regulate(originalDecision);
if (regulatedAction != null)
{
    // Execute the emotionally-regulated action instead
    ExecuteAction(regulatedAction);
}
```

## Project Versions

The repository contains multiple iterative versions showing the evolution of the model:

| Version | Key Changes |
|---|---|
| v00 | Initial fuzzy logic implementation for personality → strategy mapping |
| v01 | Added fuzzy rules for Situation Modification and Attentional Deployment |
| v03 | Refined Big Five model, improved strategy derivation |
| v04 | ScottPlot integration for visualizing fuzzy membership functions |
| v05 | Refactored architecture, BaseAgent pattern, improved strategy application |

## License

This project is part of academic research on computational emotion regulation. Please refer to the repository's license file or contact the authors for usage terms.

## References

- Gross, J. J. (1998). The emerging field of emotion regulation: An integrative review. *Review of General Psychology*, 2(3), 271–299.
- Dias, J., & Paiva, A. (2005). Feeling and reasoning: A computational model for emotional characters. *EPIA 2005*.
- The FAtiMA Toolkit: [https://github.com/GAIPS/FAtiMA-Toolkit](https://github.com/GAIPS/FAtiMA-Toolkit)
