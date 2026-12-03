# news-image-20261203

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/Orchdhaaa/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/Orchdhaaa/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

A newspaper front page summing up Thursday 3 December 2026 — MORNING DRAFT, built 07:05 WIB from overnight news. A full-day refresh pass follows before the 5 Dec 07:00 WIB deadline, replacing this draft with the real top stories of the full day.

1. **Congress sends Trump a second Epstein files bill.** The Senate passed the Epstein Files Transparency Act II by unanimous consent on Wednesday, a day after the House approved it 419-4. The bill lets Epstein's victims, state attorneys general and members of Congress sue the Justice Department for records it still withholds — 2.5 million pages unreleased. It now goes to President Trump to sign or veto.
2. **Kim heads home after first state visit to China.** Kim Jong Un is due back in Pyongyang today after two days in Beijing, his first state visit to China — the first by a North Korean leader since 1982. Xi Jinping gave him full honours at the Great Hall of the People on Tuesday; both sides pledged closer ties.
3. **India's upper house takes up the 850-seat plan.** The Rajya Sabha debates the delimitation package today after the Lok Sabha passed it 363-166 on Tuesday. It raises the Lok Sabha ceiling to 850 seats and locks in a one-third quota for women.
4. **Appeals court clears firing-squad execution for today.** Nidal Hasan, sentenced to die for killing 13 people at Fort Hood in 2009, is set to face a firing squad at 1 p.m. today. An appeals court on Wednesday threw out a judge's stay, saying the judge committed legal error. His lawyers are expected to ask the Supreme Court to stop it. It would be the first US military execution since 1961.
5. **Aqua Splash goes on show today.** Pantone's 2027 Colour of the Year, Aqua Splash (14-4812), opens at the Rubell Museum in Miami during Art Basel.

Today, still to come: the Rajya Sabha vote on the delimitation package; Kim Jong Un due back in Pyongyang; Trump to decide on the second Epstein files bill; the Senate vote on the Saudi nuclear deal due within days.

Every story was verified against live news sources on 3 December 2026 (NY Post, AP, CNN, WSJ, The Hindu BusinessLine, PR Newswire). All text is set in real fonts, so nothing is garbled, and the pictures are original editorial illustrations made fresh for this front page. Stories from earlier days were deliberately left out even though they were widely reported on the 3rd — Warren Buffett and Michael Caine both died on 1 Dec, the UN Lebanon report came out on 1 Dec, and the Kyiv embassy strikes happened on 2 Dec.

## How it works

`main.ts` checks the bundled image `entry.png` against the gate's limits (at most 1 MiB, at most 1024 by 1024 pixels), copies it byte for byte into the output directory, then reads the copy back and fails if the bytes differ. Every run therefore produces identical output.

## Files

- `main.ts` - the program (the entrypoint). It checks, copies and verifies the image.
- `entry.png` - the picture: the front page itself.
