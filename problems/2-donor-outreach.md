# 2. Donor outreach

**Who should we call next?**

> Our team has more donors than hours in the day, and plenty of folks in our community with the capacity to give who we haven't met yet. How might we use giving history, engagement, and public data like home values to spot who has the capacity to give, and figure out the best way to reach them next?
>
> *Montgomery County Food Bank*

## How it works today

Donor records live in Raiser's Edge NXT. Deciding who to contact, and what the next step should be, takes hours of looking through records. New donors, and people who gave once and stopped, are easy to miss.

## Who feels it

The food bank's development team.

## What you can't change

- **Donor data is personal information.** You will not get real donor records, and you should not go looking for real people. Work only with made-up records.
- **It has to run inside the food bank later.** Whatever you build should be something their staff can run on real records themselves, without those records leaving their control.

## A good result in one day

A working prioritization and follow-up tool built on realistic made-up donor data. For example, it shows:

- who is a first-time donor
- who has lapsed
- who is giving more over time
- who looks able to give more

with a suggested next step and a draft message for each.

## Places to start

Different teams can take different pieces of this. A few angles:

- **The weekly list.** From made-up giving history, produce a short ranked list of who to contact this week and why.
- **The lapsed donor.** Find people who gave once and stopped, and draft a first note that sounds like a person wrote it.
- **The first-time donor.** A follow-up plan for the first 90 days after a first gift.
- **The next step.** For any one donor record, suggest what to do next and draft the message.
- **Runs inside the food bank.** Design it so staff could run it on real records themselves, with nothing leaving their control.
- **No code needed:** write the rules for who gets called first and what a good follow-up says, in a form a team could turn into a tool.

## Data

See [`data/`](../data/README.md) for what's available for this problem. If you need more donor records than are provided, generate them. Claude is good at producing realistic made-up data from a description of the fields.

## Questions worth asking the food bank

- Which fields in a donor record matter most when deciding who to call?
- What would a useful weekly list look like?
- What are a few common situations? A first gift, a donor who lapsed after one gift, a steady monthly donor.
- What does a good first follow-up sound like?
