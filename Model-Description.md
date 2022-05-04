# Introduction

The COVID-19 pandemic made epidemiology modeling an urgent need
Conditions vary from population to population, even differences within population matter, and conditions changing rapidly, 
Highlighted need for sophisticated epidemiology modeling tools that are both rigorous, flexible, and can be deployed rapidly to meet changing demands
(However limitations to existing modeling approaches)

Compartment models are [most] common approach, and extended/adapted SEIR models have been widely used to model the COVID-19 pandemic.  
However, well mixed and homogeneous and so forth. 
Motivates a stochastic, network-based, individual based approach

Another critical limitation is the usability of epidemiology modeling tools. 
Sophisticated epi models are complex and require specialized skillsets (coding, software engineering, etc) to implement quickly and effectively.
This can be a barrier to implementing adequate models in time with real-world problems
Other fields with similarly complex models, such as machine learning and ___, have well-developed toolkits that facilitate the building and running of complex models, which has facilitated the accessibility and wide participation in these areas of research.
(To our knowledge), no such industry standard code libraries exist for building and running epidemiological models.

We developed the SEIRS+ framework to provide tools to epi researchers that address these problems.
SEIRS+ supports generalized stochastic, network-based, individual based models that are rigorously designed and fully configurable
Also interventions and a bunch of other features that enable running and analyzing complex scenarios
Emphasis on ease of use: straight forward to implement your own models, convenience function interfaces to reduce the amount of user coding necessary, and other resources so decision makers can simulate and generate data for configurable scenarios without any coding

In this paper we describe the disease and intervention models that are at the heart of SEIRS+
and we demonstrate the features of SEIRS+ through a series of case studies based on problems from the COVID-19 pandemic.
Further documentation of SEIRS+ features, usage guides, source code, web applications, and other resources can be found at github.


# Model

The majority of mechanistic models presented so far in the growing COVID-19 literature are well-mixed SEIR compartment models, which are poorly suited to capture changes in transmission or contact rate that occur heterogeneously across a population’s contact network. By contrast, our network-based framework allows us to assign parameters and other properties (e.g., age group, risk level, willingness to comply with an intervention) and direct interventions (e.g., testing) to individuals based on their state, connectedness in the network, or other factors. Our network model also allows us to study population structures (e.g., households, schools, workplaces, communities) that have an important impact on transmission patterns. In addition, network-based interventions, such as social distancing, case isolation, and contact tracing, can be implemented directly with corresponding real-time modifications to the contact network. This makes changes in epidemic outcomes (e.g., total infections, reproduction number) easily interpretable in terms of numbers and patterns of contacts among individuals, something that is not feasible with mean-field models.  We have already validated this model with parameters based on the COVID-19 literature (1-15), and preliminary runs make predictions consistent with other studies regarding the length of the epidemic, number of infected individuals at the epidemic peak, and the total number of infected individuals (1, 2, 5). Here we propose to evaluate network-based intervention strategies to control COVID-19 by addressing the following specific aims:


# Stochastic, network-based models of infectious disease

Individuals are represented as nodes in a contact network
Each individual has a disease state that is associated with a set of parameters
The relationships between disease states are represented by a compartment model, which encodes which states are susceptible to which disease states, and how the disease progresses from one state to another over time

We consider a stochastic SIR model on Watts–Strogatz dynamic-type networks as the ones studied by Verdasca et al.  [14] and Simöes et al.  [15]. Our setup of the model is summarized below. First, we describe the underlying SIR deterministic model with births and deaths.

2.1. Deterministic SIR model
In this model it is assumed that individuals are in one of the following three epidemiological classes: susceptible, infected or recovered. Individuals are born in a susceptible class at a rate  and they remain there until they become infected by contact with an infected individual. Infected individuals recover from infection entering the recovered class at a rate . The dynamic variables of the model are the fractions of the population in each epidemiological class, and they obey the following set of non-linear coupled differential equations:

The heart of the SEIRS+ framework is a generalized [network compartment] model that allows for [] and can be fully/generically/customly configured and parameterized in  practice. 

The heart of SEIRS+ is 
This is implemented as the CompartmentNetworkModel class. 
The user defines an instance of this class by specifying a compartment model, network layers, and other parameters and options.
The CompartmentNetworkModel instance can then be simulated, including with interventions optionally


## Compartment Models

Common general modeling technique
Population is assigned to compartments representing disease or demographic states
For example, the SEIR model divides the population into S, E, I, R states

SEIRS+, as its name implies, builds its various features on top of a compartment model
SEIRS+ is a general purpose framework, and so rather than specifying a particular compartment structure, it is designed to work with a generalized/abstraction of compartment models
In general, a compartment is state that is characterized by a) a set of susceptibilities to other states, b) a set of transitions (with probs and times) to other states, c) transmissibility parameters, and d) other parameters or metadata.
Specifying a collection of compartments and their respective susceptibilities, transitions, and transmissibilities defines a particular compartment model.
In SEIRS+, compartment model definitions are stored in dictionary objects such as the one shown in Figure X.
Users can provide compartment model specifications with a JSON file, by using a function interface for adding and parameterizing compartments, or by selecting from a set of provided pre-built compartment models. 

Compartmental models are a very general modeling technique. They are often applied to the mathematical modelling of infectious diseases. The population is assigned to compartments with labels – for example, S, I, or R, (Susceptible, Infectious, or Recovered). People may progress between compartments.

This model extends the classic SEIR model of infectious disease to represent pre-symptomatic, asymptomatic, and severely symptomatic disease states, which are of particular relevance to the SARS-CoV-2 pandemic. The classic SEIR model divides the population into susceptible (S), exposed (E), infectious (I), and recovered (R) individuals. In this extended model, the infectious subpopulation is further subdivided into pre-symptomatic (Ipre), asymptomatic (Iasym), symptomatic (Isym), and hospitalized (severely symptomatic, IH) compartments. All of these I compartments represent contagious individuals, but transmissibility, rates of progression, and other properties may vary between these disease states.

A susceptible (S) member of the population becomes infected (exposed) when making a transmissive contact with an infectious individual. Newly exposed (E) individuals first experience a latent period during which time they are not contagious (e.g., while a virus is replicating, but before shedding). Infected individuals then progress to a pre-symptomatic infectious state (Ipre), in which they are contagious but not yet presenting symptoms. Some infectious individuals go on to develop symptoms (Isym), while a portion of the population never develops symptoms despite being contagious (Iasym). A subset of symptomatic individuals progress to a severe clinical state and must be hospitalized (IH), and some fraction severe cases are fatal (F). At the conclusion of the infectious period, infected individuals enter the recovered state (R) and are no longer contagious or susceptible to infection. As in a SEIRS model, recovered individuals may become resusceptible some time after recovering (although re-susceptibility can be excluded if not applicable or desired). (Vital dynamics are also supported in these models (optional, off by default), but aren't discussed in the wiki.)

## Contact Networks

## Individual Heterogeneity

## Stochastic Dynamics

# Interventions

## Interventions Simulation Loop

## Testing

## Tracing

## Isolation

## Social Distancing

## Masking

## Vaccination

