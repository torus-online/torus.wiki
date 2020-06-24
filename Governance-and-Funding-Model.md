## Necessary Mechanisms
(unordered)

- ballot privacy to the voters, else the soundness of any funding decision might be ill-affected via coercion. (Unsure if this is necessary for board members. In fact, it may be important for board votes to be transparent as to give the non-board voters information they need to choose board members)
- transfer of power
- proposal voting periods
- hierarchal decision-making authority
- organizational roles to enable authority
- a virtuous loop where both the maintainers and the consumers benefit and flourish
- payment to contributors in the form of currency, so that they may pay for their life expenses and continue to focus on contributing

## Model Diagrams

![Value flow](https://torus-online.github.io/value-transmuting-factory.png)
![Governance](https://torus-online.github.io/non-profit-governance.png)
![Voting](https://torus-online.github.io/voting-tokens.png)

Here, voting with tokens, "community-inclusive decentralized decision-making enables a better collaborative intelligence" -- as is described in the treasury paper. 

## Studies and Evidence
> During each treasury period, project proposals are submitted, discussed, and voted for; top-ranked projects are funded from the treasury

https://eprint.iacr.org/2018/435.pdf

## Case Studies

These studies are meant to showcase how the treasury system may lead to successful outcomes for both contributors and users. They rely on certain assumptions and do not yet describe exact mechanisms of action.

### Board Member Election

1. A successful OSS org that is pleasing both its contributors and its users puts up their yearly vote to re-elect the current board members
1. The motion is called.
1. Both the users and the contributors place their votes using their tokens.
1. As the org is making those groups happy, they have voted, in the majority, to re-elect the incumbents,
1. The motion passes, and the organization continues to produce software that is satisfying to the users and compensating its contributors appropriately

### Hostile Manager

1. An organization is dealing with many cases of harassment within its contributor community, so the board puts forth a motion to amend their code-of-conduct to include rules about hostile and harassing behavior
1. The vote passes 4 - 1 among the board members, who generally see it as a positive step towards productivity. The "nay" vote was cast by the board member who has been the source of most of the complaints. He sees nothing wrong with his own behavior and sees the amendment as being overly restrictive.
1. Hostile Manager continues hostile behavior.
1. The contributors put forth a special motion to remove Hostile Manager from the board, because he is in direct violation of the code of conduct which has been officially passed.
1. The contributors vote 25 - 8 to remove the board member
1. The motion is passed and the smart contract automatically removes Hostile Manager from his position on the board as well as any company assets or secrets that comes with the position, including his right to vote on board.
1. The organization goes on to be a good working environment and continues to create great software for its users.

### Misguided User Request

1. A band of enthusiastic users gets together and put forward a vote that the next version of 'grep' shall include a chat feature.
1. Somehow, the vote passes at 200-187.
1. The board, the chairman, or someone else who has the product manger role reviews the proposal and rejects it as being wildly outside of the vision of the organization.
1. Org goes on to make grep a better grep.

### Misguided User Request #2

1. A band of enthusiastic users gets together and put forward a vote that GIMP be rewritten on the Electron platform.
1. Somehow, the vote passes at 200-187.
1. The board, the chairman, or someone else who in a technical role reviews the proposal and rejects it as being an improper technical decision.
1. Org goes on to make GIMP a better GIMP.

### On-point User Request meets Leadership Stubbornness

1. A band of enthusiastic users gets together and put forward a vote that GIMP UI be overhauled to be more user-friendly.
1. The vote passes at 200-18.
1. The board, the chairman, or the PM rejects the proposal based on the grounds that the UI is good enough already, and other priorities are important.
1. The user base is adamant that the UI needs to be rethought.
1. The org puts up their yearly vote to re-elect the current board members.
1. 3 out of 4 board members are voted out on their refusal to serve the needs of the users. 3 new board members are elected based on their commitment to listening to the users' frustrations about the UI and immediately beginning an initiative to redesign it.
1. Org goes on to make GIMP a better GIMP.

## Open Questions

1. How do contributors and users both vote? Do they use the same voting mechanisms? The same token?
1. In the study cases above, there were several situations where project leaders (experts) needed to reject proposals, because they were not inline with the project's mission or goals. How can this be facilitated through a governance mechanism?
    1. One possible solution is to have organizational roles that are authorized to overturn a certain class of proposals, even if they pass by popular vote.
    1. Should this be solved instead via "liquid democracy", handled by delegation of voting to experts? From the paper: "Liquid democracy (also known as delegative democracy) is an hybrid of direct democracy and representative democracy. It provides the benefits of both systems (whilst doing away with their drawbacks) by enabling organisations to take advantage of experts in a treasury voting process, as well as giving the stakeholders the opportunity to vote. For each project, a voter can either vote directly or delegate his/her voting power to an expert who is knowledgeable and renowned in the corresponding area."
1. In the paper "A Treasury System for Cryptocurrencies: Enabling Better Collaborative Intelligence", the described voting mechanism supposes the stake is kept when voting, and that it can, therefore, be delegated. Is that a good fit for our case, or does it make sense that votes spend stake, and therefore should be continually earned?
1. The treasury paper posits that a treasury/governance system should provide "iterative treasury periods. During each treasury period, project proposals are submitted, discussed, and voted for; top-ranked projects are then funded." What mechanism should we use to create and moderate these periods?
1. Should stake generate voting tokens? Should stake *BE* voting tokens? Or should stake simply be stake, and therefore eligible for voting indefinitely?