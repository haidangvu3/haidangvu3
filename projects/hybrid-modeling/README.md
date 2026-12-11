[← All projects](../../README.md)

# Hybrid Modeling for Dynamic Systems

**Computational biology research** · Python · MATLAB · neural networks · time-series modeling

This research explores what happens when you know part of a system’s governing equations and want to learn the remaining behavior from data. I use Python and MATLAB to work through a published hybrid-modeling approach and examine how different models behave over time.

![Original plot comparing reference and predicted trajectories for three simulation inputs](project.webp)

*Model output from the project’s full-trajectory evaluation.*

## Model comparison

A mechanistic baseline supplies the known dynamics. A learned correction term can account for behavior missing from that baseline. My work compares a feed-forward network with a long short-term memory (LSTM) model, which can use information from earlier time steps.

## Why evaluate the whole trajectory

A correction that looks good for one prediction can behave differently when the model is rolled forward and its previous predictions become inputs. I compare complete trajectories against a reference and inspect how errors evolve over time. The modeling question is whether added memory is worth the extra complexity for the trajectory being studied.

## Research scope

The figure compares full trajectories from reference and candidate models under three simulated inputs.

[Published hybrid-modeling paper](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1008472)

[← All projects](../../README.md)
