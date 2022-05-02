# Catalyst TV Episode Documentation

Welcome to the catalyst TV template documentation page!

[Catalyst TV](https://www.youtube.com/channel/UC1O886HERDjIZ-kZ-WVuYAg) is a 3-5 minute conversation with Cardano Catalyst TV is the fastest means to approach viewers to give general insights and increase reputation.

For contributors who wish to add episodes of the channel to the website, create a new branch and submit a pull request for review. You can add episodes to the path `content/en/catalystTV/fund8` files must be named the same as the corresponding proposal and be submitted as the markdown `.md` format.

Below is an example and a template to get started. Comments about the components are signaled as hashtags `#`

```
# Yaml Front matter must always be at the top of the file
---
title: "Learn token engineering elements" # title and link title must be the same
linkTitle: "Learn token engineering elements"
type: blog
# date: 2022-04-01
description: "Tokens let you design economic systems with complex incentives but understanding how to engineer these systems is shrouded in mathematics." # A small synopsis describing the 
---

{{<  youtube RGzWTKHLM04 >}} # Youtube Shortcodes must contain the double open and close curly brackets and great than and less than signs for the site to compile

## Catalyst TV - Learn token engineering elements

Tokens let you design economic systems with complex incentives but understanding how to engineer these systems is shrouded in mathematics
*Please stop by to give a comment, like and a vote for this proposal in from the Vietnamese community.* 

# problem statement and solution was copied and pasted here

- **Challenge:** Open Source Development Ecosystem  
- **Proposal:** [Learn token engineering elements](https://cardano.ideascale.com/c/idea/398799)  # link to the proposal
- **Requested Fund:** 33400

### Meet the Team:

##### **Jack O'Brien**
Haskell and Plutus software engineer. A graduate of Massey University College of Creative Arts, in Commercial Music, Technology. I am experienced in music, video, and film production. I Co-organise the Catalyst Eastern Townhall, setting up and maintaining the translation pipeline and providing open-source training materials and workshops for the community. I am studying Evolutionary & Institutional Economics. 

# summary about a team member, some exist as un-orderd lists with skills instead of a small description

[**Github**](https://github.com/PardusEidolon)

#any links to social media profiles

##### Further Information

# you can put any other information that the propers may emphasise, such as other colloborators and links to there profiel etc.

### Track the team's activities
This proposal will be using [Obit Gravity](https://github.com/orbit-love/orbit-model) as its primary KPI, and documentation and code examples will be pushed to GitHub. Progress will be measured in:

- Github issues and pull requests to documentation.
- Videos uploaded to Youtube and tracking of their view count.

# optional: if any propers have links to tracking there project paste it here other wise leave this section out

```

```
---
title: "<Title>"
linkTitle: "<Title>"
type: blog
# date: 2022-04-01
description: "<Summary>"
---

{{<  youtube <watchID> >}}

## Catalyst TV - <Proposal Name>

<Proposal Description>
*Please stop by to give a comment, like and a vote for this proposal in from the Vietnamese community.*

- **Challenge:** <Challenge Name>  
- **Proposal:** [<Proposal Title>](https://cardano.ideascale.com/c/idea/<Proposal ID>)  
- **Requested Fund:** <Requested funds>

### Meet the Team:

##### **<Name>**
<Description>

[**Social Media**](<Link>)  

#### Further Information

### Track Team activities
[**Social Media**](<Link>)  
```

