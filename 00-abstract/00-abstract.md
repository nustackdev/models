# Abstract

## Current world

- **Unit** - a service or program with its own state, processing, biz logic, and interface to other units.
- **Integration** - the plumbing between layers: serialization, type translation, error mapping, retries, protocol matching.
- **Biz logic** - what a program is for. The meaningful work, distinct from integration plumbing.

Software today is structured as a stack of layers and interconnected units. Each unit is its own world with its own language, types, and interface. Programs span layers by composing integration plumbing between them. This is historical: programming languages were designed for the in-process, single-address-space case; integration with other systems was bolted on via adapters and protocols. The language sees a function call, not an interaction; integration has no structural representation at the language level.

## Problem

The cost: biz logic gets buried under translation surfaces. Most of the work in building a real program is plumbing across layer boundaries, not the work the program is for.

## Solution

To make building software systems easier a new approach is needed:

- unified resource addressable space
- unified interaction unit that acts on that addressable space

Collapse the addressing and interaction language across units. Every resource gets a Ref; every action is an Interaction. Underlying systems stay where they live. What collapses is the biz logic to one place.

The picture flips from a stack to a hub: `db → backend → ui` becomes `{db, ui, ...} ←→ one app`. Components keep their role as state surfaces; biz logic lives in one place, expressed in one vocabulary.

## Example

A user submits an order. Today: ui posts json → backend validates → backend writes db → backend returns response → ui re-renders. Three languages, two integration seams, error mapping in both directions.

With the new model: one description names the order Ref, the input Ref, the ui state Ref, and composes them with read / validate / store / render Interactions.
