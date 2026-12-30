# ASR check (large-v3)

| line | result | differences (script → heard) | heard |
|---|---|---|---|
| a1 | BAD 0.86 | doctor → dr; cryptoqueen → crypto queen | The woman who wrote that email was Ruja Ignatova. Dr. Ruja on stage. The crypto queen to her fans. |
| a2 | OK 1.00 |  | She had a doctorate in law, and a company in Sofia, Bulgaria, called OneCoin. |
| a3 | OK 1.00 |  | Her co-founder was a Swedish-British salesman named Sebastian Greenwood. |
| a4 | CHECK 0.93 | onecoin → one coin | The pitch was simple. Bitcoin had made early buyers rich, one coin would be the next one, some called it the bitcoin killer. |
| a5 | OK 1.00 |  | You didn't buy the coin directly, you bought an education package, and the coins came with it. |
| a6 | OK 1.00 |  | And then you were paid for bringing in the next buyer, and the one after that. |
| a7 | OK 1.00 |  | On a screen, your coins grew. The price only ever seemed to go one way. |
| a8 | OK 1.00 |  | But a real cryptocurrency keeps a public record that anyone can check. OneCoin didn't have one. |
| a9 | OK 1.00 |  | Prosecutors say the price was simply set by the company. In one email, she talked about simulating ups and downs, to look real. |
| a10 | OK 1.00 |  | Privately, the founders had a name for their product, Trashy Coin. |
| a10b | OK 1.00 |  | In another email, she put it even more plainly. They weren't really mining anything, they were just telling people things. |
| a11 | OK 1.00 |  | Nobody could trace their money, and nobody could spend a single coin on anything. |
| b1 | OK 1.00 |  | None of that slowed it down. It ran on people recruiting people. Friends selling to friends. Families selling to families. |
| b2 | OK 1.00 |  | Then came the big events, Ruja on stage, under the lights, promising a coin that would change the world. |
| b3 | CHECK 0.97 | dollars → ∅ | In just two years from late 2014 to late 2016, the company took in more than $4 billion. |
| b4 | OK 1.00 |  | According to the court filings, nearly $3 billion of that was counted as profit. |
| b5 | BAD 0.88 | three hundred → 300; dollars → ∅ | Greenwood alone took a cut of the sales every month. By the end, about $300 million. |
| b5b | OK 1.00 |  | In one message to her brother Greenwood called the people buying the coin idiots. |
| b6 | OK 1.00 |  | Millions of people, real money in, numbers on a screen out. |
| b7 | OK 1.00 |  | And a promise that, any day now, the coin would be listed on a real exchange, where you could finally sell it. |
| b7c | OK 1.00 |  | Inside one of her emails set out the goals for the price. Always close the day high, build confidence. |
| b8 | OK 1.00 |  | That day never came. |
| b9 | OK 1.00 |  | Because you can't list a coin that doesn't really exist. |
| b9b | OK 1.00 |  | In 2014 she had written to Greenwood that this might not be something to be proud of. Except in private, she added, when they made the money. |
| d1 | OK 1.00 |  | Most of it, nobody can point to. But some trails were followed all the way to a courtroom. |
| d2 | OK 1.00 |  | The biggest runs through a man named Mark Scott, a partner at a large American law firm. |
| d3 | OK 1.00 |  | In 2016, he set up a set of investment funds in the British Virgin Islands. He called them the Fenero funds. |
| d4 | OK 1.00 |  | On paper, the money inside came from wealthy European families. |
| d5 | BAD 0.87 | four hundred → 400; dollars → ∅ | In reality, according to the jury, it was about $400 million of OneCoin money. |
| d6 | OK 1.00 |  | The funds made the money look like a respectable investment. Then it moved on. |
| d7 | BAD 0.84 | fifty → 50; dollars → ∅ | Scott was paid more than $50 million for it. |
| d8 | OK 1.00 |  | He bought a yacht, luxury cars, houses by the sea, |
| d8b | BAD 0.85 | fifty seven → 57; ruja's → rujar's | A 57-foot yacht, homes on Cape Cod, all paid for, prosecutors said, with Rujar's money. |
| d9 | BAD 0.82 | once ruja's → wants ruge's | A second trail, a businessman named Gilbert Armenta, wants Ruge's boyfriend. |
| d10 | BAD 0.80 | three hundred → 300; dollars → ∅ | He admitted laundering about $300 million of OneCoin money. |
| d11 | OK 1.00 |  | A third, the company's own head of legal and compliance, the person meant to keep it honest. |
| d12 | BAD 0.73 | a hundred and ten → 110; dollars → ∅ | Prosecutors say she arranged the transfer of $110 million. |
| d12b | OK 1.00 |  | And when Scott was arrested in 2018, prosecutors say she panicked and started burning documents. |
| d13 | OK 1.00 |  | And then there were the homes, two flats in London, registered to the woman who had vanished. |
| d14 | OK 1.00 |  | Add up the amounts named in these court cases, and you reach about a billion dollars. |
| d15 | OK 1.00 |  | Out of more than four. |
| e1 | OK 1.00 |  | The people around her were not so lucky. |
| e2 | OK 1.00 |  | Greenwood was arrested at his home on a Thai island in 2018. He pleaded guilty. |
| e3 | BAD 0.86 | twenty → 20; three hundred → 300; dollars → ∅ | In 2023, a judge in New York gave him 20 years in prison, and ordered him to forfeit $300 million. |
| e3b | OK 1.00 |  | I destroyed my life, he told the court, and caused irreparable harm to many others. |
| e4 | OK 1.00 |  | Mark Scott was convicted at trial. In 2024 he got 10 years. |
| e4b | BAD 0.80 | seventeen → 17 | Prosecutors had asked for 17. |
| e5 | OK 1.00 |  | Gilbert Armenta, 5 years, the head of compliance, 4. |
| e6 | OK 1.00 |  | Her brother cooperated with prosecutors and testified against Scott. He walked free with the time he had already served. |
| e7 | OK 1.00 |  | And the victims? Prosecutors said most of them would probably never get any of their money back. |
| e8 | CHECK 0.94 | forty → 40; dollars → ∅ | In April this year the Justice Department finally opened a claims process. About $40 million, for people who bought between 2014 and 2019. |
| e9 | OK 1.00 |  | In Germany, prosecutors sold the two London flats, about 10 million euros, set aside for victims. |
| e10 | BAD 0.88 | fifty → 50 | 50 million, give or take, against 4 billion. |
| f1 | CHECK 0.96 | dollars → ∅ | So, as of the end of December, more than $4 billion in. |
| f2 | CHECK 0.93 | fifty → 50 | Roughly a billion traced in court. About 50 million on its way back to victims. |
| f3 | OK 1.00 |  | Her partner, the lawyer, the ex-boyfriend and the compliance chief, all sentenced, her brother, free, and the founder, missing for more than nine years. |
| f4 | OK 1.00 |  | and an email from 2014, which laid out the plan before the first coin was ever sold. |
| f5 | OK 1.00 |  | Take the money, run. Blame someone else. |
| f6 | OK 1.00 |  | Nine years on, only one part of that plan is certain, she ran. |
| f7 | OK 1.00 |  | This is Siphon Files. Every claim in this video is sourced in the description. |
| h1 | OK 1.00 |  | which leaves the one person who knows where the rest is. |
| h2 | CHECK 0.95 | eleventh → 11th | In 2022, the FBI put Ruja Ignatova on its 10 most wanted list. Only the 11th woman in the list's history. |
| h2b | OK 1.00 |  | Europol had already added her to Europe's most wanted list that spring. |
| h3 | CHECK 0.96 | dollars → ∅ | Two years later, the American government raised the reward to $5 million. |
| h3b | CHECK 0.96 | travelling → traveling | The FBI says she may be traveling on a German passport, to the Emirates, to Russia, to Germany, to Greece, or somewhere in Eastern Europe. |
| h4 | OK 1.00 |  | Germany has filed its own charges, so has Bulgaria, both cases are waiting for a defendant who isn't there. |
| h5 | OK 1.00 |  | There's a darker theory. In 2023, a Bulgarian investigative outlet published police documents claiming she was killed in 2018. |
| h6 | OK 1.00 |  | But the documents were unsigned, the source was reportedly drunk, and no authority has ever confirmed it. |
| h7 | OK 1.00 |  | As of this video, the FBI still lists her as wanted, alive, as far as the law is concerned. |
| h8 | OK 1.00 |  | Maybe she's living somewhere under a new name. Maybe she's gone. Nobody can say. |
| h9 | OK 1.00 |  | And wherever she is, the money she took with her is somewhere too. |
| k1 | OK 1.00 |  | By 2017, investigators in several countries were closing in. |
| k1b | CHECK 0.91 | eighteen → 18 | In India, police had already arrested 18 people for selling it. |
| k2 | CHECK 0.96 | twelfth → 12th | On the 12th of October, a court in New York quietly charged Ruja Ignatova with fraud and money laundering. The charges were sealed. |
| k3 | OK 1.00 |  | The FBI believes she may have been tipped off. |
| k4 | CHECK 0.91 | twenty fifth → 25th | Thirteen days later, on the 25th, she boarded an ordinary-budget flight from Sofia to Athens. |
| k5 | OK 1.00 |  | She landed, and that is the last confirmed sighting of her. |
| k6 | OK 1.00 |  | No arrest, no body, no bank transfer anyone could follow, she just stopped. |
| k7 | OK 1.00 |  | Back in Sofia, her company kept selling. Her younger brother, Konstantin, stepped up to run it. |
| k8 | OK 1.00 |  | He told investors the coin was real, and that a public launch was coming. Prosecutors later said, none of that was true. |
| k9 | OK 1.00 |  | The coins kept going on sale, the money kept coming in. |
| k10 | OK 1.00 |  | And the question the rest of this video is about is simple. Where did it all go? |
| t1 | OK 1.00 |  | August 2014. Two people are planning a new cryptocurrency. One of them writes an email about how it should end. |
| t2 | OK 1.00 |  | She calls it the exit strategy. And the first option on her list is this. |
| t3 | OK 1.00 |  | Take the money and run and blame someone else. |
| t4 | OK 1.00 |  | Three years later, she got on a flight from Sofia to Athens, and she was never seen again. |
| t5 | CHECK 0.97 | dollars → ∅ | By then, people around the world had put more than $4 billion into her coin. |
| t6 | BAD 0.87 | forty → 40; dollar → ∅; hundred → 100 | So far, American prosecutors have about 40 million of it ready to give back. Roughly $1 in every 100. |
| t7 | OK 1.00 |  | This is the story of where the rest went. |

24 lines to look at

## Words heard with low confidence (p < 0.6)

| line | words |
|---|---|
| a1 | crypto@5.0s p0.49 |
| a4 | bitcoin@6.0s p0.35 |
| a6 | And@0.0s p0.44 |
| a10 | Coin.@3.1s p0.51 |
| b7c | one@0.5s p0.49 |
| b9 | Because@0.0s p0.51 |
| d8b | A@0.0s p0.40, homes@1.5s p0.51 |
| d11 | A@0.0s p0.59 |
| d13 | And@0.0s p0.52 |
| d15 | Out@0.0s p0.32 |
| e3b | I@0.0s p0.21 |
| e7 | And@0.0s p0.52 |
| e9 | 10@3.6s p0.47 |
| h2 | most@3.8s p0.41 |
| h3b | traveling@1.4s p0.59 |
| k2 | the@0.2s p0.57 |
| t6 | 100.@6.4s p0.54 |
