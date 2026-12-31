# Volt Dev — WE MP Analytics Assistant (test build)

Volt Dev is the testing copy of Volt, the read-only analytics assistant for
the Wheelseye MP business. Changes are tried here first, before they go to
the live Volt plugin. Ask it a question in plain English; it resolves the
wording, writes the SQL, runs it against Redshift, and hands back the answer.

## Install

    /plugin marketplace add Aakash-1499/volt-we-mp-analytics-assistant-dev
    /plugin install volt-dev@volt-dev-marketplace

Requires the Redshift MCP server configured in your Claude setup.
It can be installed alongside the live `volt` plugin.

## Using it

Volt Dev only activates when your message contains the word **vdev**.
It will not trigger on its own, however analytics-sounding your question is.

    vdev what were placements last week by region?
    vdev show me results for the price modulator experiment

## What it knows

| File | What it holds |
|---|---|
| mp_business_context.csv | the business, both market sides, the journeys |
| mp_ods_documentation.md | tables: columns, meanings, sample values |
| mp_vocabulary.md | stakeholder shorthand → canonical names |
| mp_metrics_documentation.md | metric dictionary with pre-written SQL |
| mp_ab_experiments.md | live experiments, variants, config IDs |
| mp_clickstream_events.md | app/web events for user-journey funnels |
| mp_analytics_guardrails.md | hard limits on what Volt Dev may do |
| mp_output_template.csv | output format template |
| mp_table_relationships.md | how the tables join (dev only) |

## Staying current

These files are generated from the dev copies of the source documents and
published here automatically. When a new version ships you'll see an
**Update** prompt on the plugin — click it to pick up the latest.

## Read-only

Volt Dev never writes. SELECT queries only: no inserts, updates, schema
changes, or dashboard edits. See mp_analytics_guardrails.md.
