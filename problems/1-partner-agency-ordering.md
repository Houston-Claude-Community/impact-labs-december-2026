# 1. Partner agency ordering

**A better front door on an old system**

> Our partner agencies place orders through Primarius, which gets the job done but isn't easy to use. How might we build a simpler, friendlier front door that makes ordering faster for pantries, without replacing the system underneath?
>
> *Montgomery County Food Bank*

## How it works today

About 95 partner agencies, mostly pantries, order food from the food bank through a system called Primarius. It will not be replaced until Feeding America's new system arrives, which is about two years away.

Unusual donations are a sore spot. A pallet of pool floats or frozen bread can't easily be listed, so staff handle those by hand.

## Who feels it

- Partner agencies placing orders
- The food bank staff who manage inventory

## What you can't change

- **Primarius stays.** It is the system of record. Anything new has to sit beside it.
- **Data moves in batches.** Expect to exchange files with it, possibly once a day, not a live connection.

## A good result in one day

A working ordering page for agencies that:

- reads an export of available inventory
- lets staff post a one-off item in about a minute
- produces orders in a format Primarius can take in

You don't need all three. One of them working well is a real result.

## Places to start

Different teams can take different pieces of this. A few angles:

- **The agency's side.** A simple, phone-friendly page where a pantry sees what's available and places an order in a couple of minutes.
- **The one-off item.** A quick way for staff to post an unusual donation, with a photo and a quantity, and let agencies claim it.
- **The bridge.** Something that turns an inventory export into a clean list agencies can read, and turns their orders back into a file the existing system accepts.
- **Ordering by conversation.** An agency says what it needs in plain words, and the tool builds the order from what's in stock.
- **No code needed:** map the ordering steps as they are today, mark where agencies get stuck, and design the page a team could build.

## Data

See [`data/`](../data/README.md) for what's available for this problem.

## Questions worth asking the food bank

- What does an agency see when they order today, and where do they get stuck?
- What does an inventory export look like, and how often could one be produced?
- What does Primarius need in order to accept an order from outside?
- What happens today when an odd donation comes in?
