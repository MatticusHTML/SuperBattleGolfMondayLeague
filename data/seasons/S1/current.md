# Season 1: Monday League (live, full stats)

This file is the source of truth for Season 1. The site reads only the JSON block
below. To log a Monday, add a new match object to the end of `matches` and update
`updated`. Never delete old matches. See AGENTS.md for the full field guide.

```json
{
  "name": "Super Battle Golf League",
  "season": "S1",
  "seasonLabel": "Season 1: Monday League",
  "updated": "Dec 8, 2026 · morning PT",
  "seasonEnd": "2026-12-31",
  "matches": [
    {
      "date": "Mon Jun 8",
      "label": "Night 1",
      "course": "Woodland Bay",
      "par": 5,
      "holes": 45,
      "results": [
        { "player": "rogue",       "place": 1, "score": 3970, "holesWon": 10, "holesDone": 42, "parDelta": -7,  "knockouts": 76 },
        { "player": "sandman",     "place": 2, "score": 3850, "holesWon": 6,  "holesDone": 43, "parDelta": 5,   "knockouts": 84 },
        { "player": "princegames", "place": 3, "score": 3740, "holesWon": 5,  "holesDone": 44, "parDelta": 25,  "knockouts": 90 },
        { "player": "matticus",    "place": 4, "score": 3670, "holesWon": 5,  "holesDone": 38, "parDelta": 32,  "knockouts": 157 },
        { "player": "cunder",      "place": 5, "score": 3580, "holesWon": 5,  "holesDone": 40, "parDelta": 43,  "knockouts": 97 },
        { "player": "toiletduck",  "place": 6, "score": 3570, "holesWon": 8,  "holesDone": 37, "parDelta": 12,  "knockouts": 66 },
        { "player": "jester",      "place": 7, "score": 3480, "holesWon": 4,  "holesDone": 35, "parDelta": 23,  "knockouts": 107 },
        { "player": "slack",       "place": 8, "score": 1080, "holesWon": 2,  "holesDone": 5,  "parDelta": -4,  "knockouts": 10 }
      ],
      "note": "Rogue ran away with it. Toilet Duck quietly won 8 holes and still landed 6th. Slack joined late for the last five holes and still posted a cool 1080."
    },
    {
      "date": "Mon Jun 15",
      "label": "Night 2",
      "par": 5,
      "holes": 45,
      "image": "assets/img/nights/night-2.png",
      "imageCrop": true,
      "championImage": "assets/img/players/cunder-champion.png",
      "results": [
        { "player": "cunder",      "place": 1, "score": 3935, "holesWon": 5,  "holesDone": 41, "parDelta": 7,  "knockouts": 71 },
        { "player": "princegames", "place": 2, "score": 3915, "holesWon": 11, "holesDone": 42, "parDelta": 1,  "knockouts": 73 },
        { "player": "sandman",     "place": 3, "score": 3835, "holesWon": 10, "holesDone": 40, "parDelta": 1,  "knockouts": 73 },
        { "player": "jester",      "place": 4, "score": 3835, "holesWon": 7,  "holesDone": 43, "parDelta": 9,  "knockouts": 7 },
        { "player": "toiletduck",  "place": 5, "score": 3750, "holesWon": 8,  "holesDone": 40, "parDelta": 19, "knockouts": 63 },
        { "player": "matticus",    "place": 6, "score": 3720, "holesWon": 1,  "holesDone": 37, "parDelta": 24, "knockouts": 165 },
        { "player": "rogue",       "place": 7, "score": 3690, "holesWon": 3,  "holesDone": 37, "parDelta": -3, "knockouts": 97 }
      ],
      "note": "Princegames had the win lined up until Matticus stepped into the mine lane. Cunder snuck through and stole the night."
    },
    {
      "date": "Mon Jun 22",
      "label": "Night 3",
      "par": 5,
      "holes": 45,
      "image": "assets/img/nights/night-3.png",
      "video": "https://youtu.be/EjJkM-lY-Ts",
      "results": [
        { "player": "sandman",     "place": 1, "score": 3930, "holesWon": 13, "holesDone": 42, "parDelta": 14, "knockouts": 66 },
        { "player": "cunder",      "place": 2, "score": 3890, "holesWon": 6,  "holesDone": 44, "parDelta": 7,  "knockouts": 94 },
        { "player": "matticus",    "place": 3, "score": 3770, "holesWon": 1,  "holesDone": 36, "parDelta": 23, "knockouts": 136 },
        { "player": "jester",      "place": 4, "score": 3610, "holesWon": 6,  "holesDone": 38, "parDelta": 18, "knockouts": 84 },
        { "player": "rogue",       "place": 5, "score": 3510, "holesWon": 7,  "holesDone": 39, "parDelta": 2,  "knockouts": 85 },
        { "player": "princegames", "place": 6, "score": 3510, "holesWon": 6,  "holesDone": 41, "parDelta": 19, "knockouts": 102 },
        { "player": "toiletduck",  "place": 7, "score": 3060, "holesWon": 4,  "holesDone": 34, "parDelta": 10, "knockouts": 2 },
        { "player": "slack",       "place": 8, "score": 2010, "holesWon": 2,  "holesDone": 12, "parDelta": 2,  "knockouts": 19 }
      ],
      "note": "Sandman put in the work and walked away with absolute dominance: thirteen holes won and the gold. Princegames dug in at the end and refused to let Matticus take the lead. Déjà vu from Night 2, only this time Jester played the chaos card and handed Sandman the hard W. Cunder said it best in the DMs. Toilet Duck had to bail on hole 37, but his board froze right there: 3060 and done."
    },
    {
      "date": "Mon Jun 29",
      "label": "Night 4",
      "par": 5,
      "holes": 45,
      "image": "assets/img/nights/night-4.png",
      "championImage": "assets/img/players/princegames-champion.png",
      "technicalError": true,
      "results": [
        { "player": "princegames", "place": 1, "score": 4665, "holesWon": 12, "holesDone": 43, "parDelta": 4,  "knockouts": 120 },
        { "player": "jester",      "place": 2, "score": 4660, "holesWon": 8,  "holesDone": 42, "parDelta": 8,  "knockouts": 95 },
        { "player": "toiletduck",  "place": 3, "score": 4480, "holesWon": 9,  "holesDone": 41, "parDelta": 12, "knockouts": 55 },
        { "player": "rogue",       "place": 4, "score": 4400, "holesWon": 7,  "holesDone": 40, "parDelta": -2, "knockouts": 88 },
        { "player": "cunder",      "place": 5, "score": 4290, "holesWon": 6,  "holesDone": 42, "parDelta": 9,  "knockouts": 99 },
        { "player": "sandman",     "place": 6, "score": 4275, "holesWon": 8,  "holesDone": 39, "parDelta": 14, "knockouts": 70 },
        { "player": "matticus",    "place": 7, "score": 4050, "holesWon": 2,  "holesDone": 36, "parDelta": 25, "knockouts": 145 }
      ],
      "note": "A high-scoring slugfest. Princegames came out swinging with roughly 120 hits, the most aggressive round of his life, and edged Jester by a heartbreaking five points: 4665 to 4660. Matticus brought the chaos as always but landed dead last for his trouble. The lasting image: at the very end Cunder led a full attack on Jester, just to make the runner-up sweat one more time."
    },
    {
      "date": "Mon Jul 13",
      "label": "Night 5",
      "course": "Jungle",
      "par": 5,
      "holes": 45,
      "championImage": "assets/img/players/cunder-champion.png",
      "results": [
        { "player": "cunder",      "place": 1, "score": 3640, "holesWon": 11, "holesDone": 40, "parDelta": 12,  "knockouts": 43 },
        { "player": "jester",      "place": 2, "score": 3560, "holesWon": 7,  "holesDone": 43, "parDelta": 13,  "knockouts": 70 },
        { "player": "princegames", "place": 3, "score": 3510, "holesWon": 8,  "holesDone": 43, "parDelta": -2,  "knockouts": 79 },
        { "player": "sandman",     "place": 4, "score": 3485, "holesWon": 5,  "holesDone": 43, "parDelta": -4,  "knockouts": 67 },
        { "player": "toiletduck",  "place": 5, "score": 3415, "holesWon": 9,  "holesDone": 40, "parDelta": 17,  "knockouts": 60 },
        { "player": "rogue",       "place": 6, "score": 3325, "holesWon": 5,  "holesDone": 38, "parDelta": -16, "knockouts": 90 }
      ],
      "note": "Prince was up 300 and getting dogpiled, so he ice-gunned four of them on the 3rd-to-last hole. One item flipped the lobby. Cunder rode the chaos from 5th to gold after joining late. Rogue brought the violence and still finished last."
    },
    {
      "date": "Mon Jul 20",
      "label": "Night 6",
      "course": "Crosswalk",
      "par": 5,
      "holes": 45,
      "image": "assets/img/nights/night-6.png",
      "video": "https://youtu.be/tb-Iy0Xq1pQ",
      "results": [
        { "player": "sandman",     "place": 1, "score": 3700, "holesWon": 9, "holesDone": 41, "parDelta": -4,  "knockouts": 84 },
        { "player": "rogue",       "place": 2, "score": 3585, "holesWon": 9, "holesDone": 40, "parDelta": -5,  "knockouts": 82 },
        { "player": "cunder",      "place": 3, "score": 3495, "holesWon": 4, "holesDone": 42, "parDelta": 18,  "knockouts": 86 },
        { "player": "princegames", "place": 4, "score": 3465, "holesWon": 6, "holesDone": 41, "parDelta": 10,  "knockouts": 64 },
        { "player": "jester",      "place": 5, "score": 3425, "holesWon": 7, "holesDone": 40, "parDelta": 6,   "knockouts": 61 },
        { "player": "matticus",    "place": 6, "score": 3255, "holesWon": 1, "holesDone": 30, "parDelta": 35,  "knockouts": 154 },
        { "player": "toiletduck",  "place": 7, "score": 3240, "holesWon": 2, "holesDone": 36, "parDelta": 4,   "knockouts": 68 },
        { "player": "slack",       "place": 8, "score": 2480, "holesWon": 7, "holesDone": 28, "parDelta": 10,  "knockouts": 43 }
      ]
    },
    {
      "date": "Mon Aug 3",
      "label": "Night 7",
      "holes": 45,
      "image": "assets/img/nights/night-7.png",
      "results": [
        { "player": "jester",      "place": 1, "score": 3680, "holesWon": 12, "holesDone": 40, "parDelta": 3,  "knockouts": 48 },
        { "player": "cunder",      "place": 2, "score": 3500, "holesWon": 10, "holesDone": 40, "parDelta": 9,  "knockouts": 87 },
        { "player": "sandman",     "place": 3, "score": 3435, "holesWon": 11, "holesDone": 36, "parDelta": 8,  "knockouts": 70 },
        { "player": "rogue",       "place": 4, "score": 3335, "holesWon": 5,  "holesDone": 39, "parDelta": 14, "knockouts": 82 },
        { "player": "toiletduck",  "place": 5, "score": 3230, "holesWon": 3,  "holesDone": 37, "parDelta": 23, "knockouts": 64 },
        { "player": "matticus",    "place": 6, "score": 3155, "holesWon": 1,  "holesDone": 34, "parDelta": 20, "knockouts": 138 },
        { "player": "princegames", "place": 7, "score": 3100, "holesWon": 3,  "holesDone": 21, "parDelta": 1,  "knockouts": 57 }
      ],
      "note": "Jester ran wire to wire behind twelve holes won, no drama needed. Sandman disconnected right before the final horn and still held on for third, his 3435 was already in the bank. Matticus stacked 138 knockouts and still finished second to last, the most Matticus stat line possible."
    },
    {
      "date": "Mon Aug 10",
      "label": "Night 8",
      "course": "Serpent Trail",
      "par": 5,
      "holes": 45,
      "image": "assets/img/nights/night-8.png",
      "video": "https://youtu.be/LmzXzFNH5cI",
      "results": [
        { "player": "sandman",     "place": 1, "score": 3910, "holesWon": 14, "holesDone": 42, "parDelta": -7, "knockouts": 62 },
        { "player": "cunder",      "place": 2, "score": 3675, "holesWon": 7,  "holesDone": 40, "parDelta": 16, "knockouts": 87 },
        { "player": "rogue",       "place": 3, "score": 3640, "holesWon": 6,  "holesDone": 34, "parDelta": -6, "knockouts": 71 },
        { "player": "princegames", "place": 4, "score": 3540, "holesWon": 7,  "holesDone": 40, "parDelta": -12,"knockouts": 82 },
        { "player": "toiletduck",  "place": 5, "score": 3470, "holesWon": 4,  "holesDone": 38, "parDelta": 6,  "knockouts": 74 },
        { "player": "jester",      "place": 6, "score": 3400, "holesWon": 6,  "holesDone": 41, "parDelta": 35, "knockouts": 70 },
        { "player": "matticus",    "place": 7, "score": 3350, "holesWon": 1,  "holesDone": 32, "parDelta": 8,  "knockouts": 126 }
      ],
      "note": "Sandman got jumped from every angle all night and still kept sinking shots, the man was unleashed. Cunder made Matticus his personal target, so Matticus and Princegames struck up a scrappy alliance just to survive, the handshake heard round the lobby. Toilet Duck just really, really liked shooting Matticus too. Fourteen holes won and the best par in the lobby got Sandman the gold, while Matticus finished dead last for the second time this season but broke his own KO record with 126."
    },
    {
      "date": "Mon Aug 17",
      "label": "Night 9",
      "holes": 45,
      "image": "assets/img/nights/night-9.jpg",
      "video": "https://youtu.be/qt1hDOcfkKI",
      "results": [
        { "player": "princegames", "place": 1, "score": 3370, "holesWon": 10, "holesDone": 42, "parDelta": 41, "knockouts": 96 },
        { "player": "cunder",      "place": 2, "score": 3320, "holesWon": 8,  "holesDone": 40, "parDelta": 10, "knockouts": 76 },
        { "player": "sandman",     "place": 3, "score": 3310, "holesWon": 11, "holesDone": 39, "parDelta": 18, "knockouts": 81 },
        { "player": "matticus",    "place": 4, "score": 3270, "holesWon": 7,  "holesDone": 40, "parDelta": 26, "knockouts": 120 },
        { "player": "toiletduck",  "place": 5, "score": 3085, "holesWon": 4,  "holesDone": 38, "parDelta": 5,  "knockouts": 77 },
        { "player": "rogue",       "place": 6, "score": 3055, "holesWon": 3,  "holesDone": 33, "parDelta": -3, "knockouts": 69 },
        { "player": "jester",      "place": 7, "score": 2650, "holesWon": 2,  "holesDone": 30, "parDelta": 9,  "knockouts": 84 }
      ],
      "note": "Jester pulled off a late rescue, rocket-clubbing Matticus forward and clearing the enemies in his path, pure teamwork. Toilet Duck and Cunder took it personally and turned their guns on both of them for the rest of the night. Sandman, playing under his Aaron alias, was lights-out on first-place finishes most of the match. Princegames slipped clean through all the chaos and stole the win anyway."
    },
    {
      "date": "Mon Aug 24",
      "label": "Night 10",
      "holes": 45,
      "image": "assets/img/nights/night-10.jpg",
      "video": "https://youtu.be/yV6JZRQV0Jg",
      "results": [
        { "player": "jester",      "place": 1, "score": 3555, "holesWon": 12, "holesDone": 41, "parDelta": 14, "knockouts": 44 },
        { "player": "cunder",      "place": 2, "score": 3320, "holesWon": 8,  "holesDone": 38, "parDelta": 18, "knockouts": 67 },
        { "player": "rogue",       "place": 3, "score": 3270, "holesWon": 5,  "holesDone": 40, "parDelta": 14, "knockouts": 79 },
        { "player": "sandman",     "place": 4, "score": 3260, "holesWon": 8,  "holesDone": 43, "parDelta": 26, "knockouts": 79 },
        { "player": "princegames", "place": 5, "score": 3155, "holesWon": 10, "holesDone": 39, "parDelta": 20, "knockouts": 100 },
        { "player": "toiletduck",  "place": 6, "score": 3105, "holesWon": 1,  "holesDone": 34, "parDelta": 3,  "knockouts": 57 },
        { "player": "matticus",    "place": 7, "score": 2955, "holesWon": 1,  "holesDone": 35, "parDelta": 15, "knockouts": 134 }
      ],
      "note": "Jester's twelve holes won carried it wire to wire. Sandman quietly racked up the most holes finished in the lobby, forty-three, and still only landed fourth. Toilet Duck stayed disciplined off the tee for the best par in the lobby despite finishing near the bottom. Matticus set a new personal high with 134 knockouts and finished dead last for the third time this season, at this point it might just be his brand."
    },
    {
      "date": "Mon Aug 31",
      "label": "Night 11",
      "holes": 45,
      "image": "assets/img/nights/night-11.jpg",
      "video": "https://youtu.be/GK8sNJLODkA",
      "results": [
        { "player": "jester",      "place": 1, "score": 3650, "holesWon": 11, "holesDone": 43, "parDelta": 31, "knockouts": 59 },
        { "player": "sandman",     "place": 2, "score": 3555, "holesWon": 3,  "holesDone": 37, "parDelta": -4, "knockouts": 100 },
        { "player": "cunder",      "place": 3, "score": 3400, "holesWon": 13, "holesDone": 39, "parDelta": 4,  "knockouts": 73 },
        { "player": "princegames", "place": 4, "score": 3380, "holesWon": 6,  "holesDone": 37, "parDelta": -5, "knockouts": 125 },
        { "player": "matticus",    "place": 5, "score": 3295, "holesWon": 5,  "holesDone": 25, "parDelta": 13, "knockouts": 68 },
        { "player": "toiletduck",  "place": 6, "score": 3230, "holesWon": 6,  "holesDone": 34, "parDelta": 10, "knockouts": 87 },
        { "player": "rogue",       "place": 7, "score": 2020, "holesWon": 1,  "holesDone": 14, "parDelta": 1,  "knockouts": 29 }
      ],
      "note": "Jester backed up Night 10 with another wire-to-wire win, forty-three holes finished along the way. Cunder posted the most holes won in the lobby, thirteen, but still had to settle for third. Princegames quietly had the best par and the most knockouts in the match, one hundred twenty-five, and still only landed fourth. Rogue had a night to forget, stuck on fourteen holes finished and dead last. Matticus stayed off the bottom of the board for once, a small win in itself."
    },
    {
      "date": "Mon Sep 7",
      "label": "Night 12",
      "course": "Roundabout",
      "par": 4,
      "holes": 45,
      "results": [
        { "player": "sandman",     "place": 1, "score": 3800, "holesWon": 14, "holesDone": 38, "parDelta": 3,  "knockouts": 66 },
        { "player": "rogue",       "place": 2, "score": 3700, "holesWon": 9,  "holesDone": 40, "parDelta": -8, "knockouts": 49 },
        { "player": "princegames", "place": 3, "score": 3695, "holesWon": 6,  "holesDone": 41, "parDelta": 2,  "knockouts": 52 },
        { "player": "toiletduck",  "place": 4, "score": 3430, "holesWon": 3,  "holesDone": 36, "parDelta": 17, "knockouts": 71 },
        { "player": "cunder",      "place": 5, "score": 3370, "holesWon": 9,  "holesDone": 34, "parDelta": 3,  "knockouts": 66 },
        { "player": "jester",      "place": 6, "score": 3215, "holesWon": 4,  "holesDone": 37, "parDelta": 16, "knockouts": 44 }
      ],
      "note": "Sandman logged in under his Aaron alias and ran away with it, fourteen holes won and the gold. Rogue bounced back hard from his Night 11 disaster with the best par in the lobby and a runner-up finish. Toilet Duck brought the most knockouts, seventy-one, despite landing mid-pack. Jester's two-night win streak snapped hard with a last-place finish. Matticus sat this one out."
    },
    {
      "date": "Mon Sep 14",
      "label": "Night 13",
      "holes": 45,
      "results": [
        { "player": "jester",      "place": 1, "score": 3570, "holesWon": 7,  "holesDone": 42, "parDelta": 13, "knockouts": 73 },
        { "player": "princegames", "place": 2, "score": 3510, "holesWon": 6,  "holesDone": 44, "parDelta": 12, "knockouts": 93 },
        { "player": "toiletduck",  "place": 3, "score": 3420, "holesWon": 9,  "holesDone": 39, "parDelta": 11, "knockouts": 71 },
        { "player": "rogue",       "place": 4, "score": 3320, "holesWon": 4,  "holesDone": 37, "parDelta": -4, "knockouts": 76 },
        { "player": "cunder",      "place": 5, "score": 3205, "holesWon": 6,  "holesDone": 37, "parDelta": 16, "knockouts": 79 },
        { "player": "sandman",     "place": 6, "score": 3100, "holesWon": 11, "holesDone": 37, "parDelta": -6, "knockouts": 98 },
        { "player": "matticus",    "place": 7, "score": 2910, "holesWon": 2,  "holesDone": 36, "parDelta": 26, "knockouts": 176 },
        { "player": "hiddenplus",  "place": 8, "score": 1130, "holesWon": 0,  "holesDone": 13, "parDelta": 24, "knockouts": 49 }
      ],
      "note": "Jester bounced back with another win, his third gold in four nights. Princegames quietly posted the most holes finished in the lobby, forty-four. Sandman had the most holes won and the best par of the night but still only landed sixth. Matticus obliterated his own knockout record with a wild 176, though it wasn't enough to escape the back of the pack. Hidden Plus made his Season 1 debut, a rough first night, but he'll get his shot to climb next season."
    },
    {
      "date": "Mon Sep 21",
      "label": "Night 14",
      "holes": 45,
      "image": "assets/img/nights/night-14.jpg",
      "results": [
        { "player": "princegames", "place": 1, "score": 3845, "holesWon": 10, "holesDone": 40, "parDelta": 12, "knockouts": 75 },
        { "player": "sandman",     "place": 2, "score": 3775, "holesWon": 6,  "holesDone": 40, "parDelta": -4, "knockouts": 97 },
        { "player": "cunder",      "place": 3, "score": 3580, "holesWon": 7,  "holesDone": 39, "parDelta": 12, "knockouts": 99 },
        { "player": "toiletduck",  "place": 4, "score": 3560, "holesWon": 3,  "holesDone": 37, "parDelta": 14, "knockouts": 75 },
        { "player": "matticus",    "place": 5, "score": 3555, "holesWon": 4,  "holesDone": 31, "parDelta": 23, "knockouts": 146 },
        { "player": "rogue",       "place": 6, "score": 3550, "holesWon": 4,  "holesDone": 27, "parDelta": -16,"knockouts": 75 },
        { "player": "jester",      "place": 7, "score": 3330, "holesWon": 10, "holesDone": 37, "parDelta": 20, "knockouts": 64 },
        { "player": "hiddenplus",  "place": 8, "score": 3005, "holesWon": 1,  "holesDone": 33, "parDelta": 75, "knockouts": 44 }
      ],
      "note": "Princegames took his third gold of the season, edging Sandman by seventy points while the middle of the board turned into a knife fight: places four through six finished within ten points of each other. Jester tied for the most holes won with ten and still ended up seventh. Rogue had the best par in the lobby at minus sixteen but only finished twenty-seven holes. Matticus led the knockouts again with 146. Hidden Plus more than doubled his debut score, and a plus seventy-five on par says he went for it."
    },
    {
      "date": "Mon Sep 28",
      "label": "Night 15",
      "holes": 45,
      "results": [
        { "player": "toiletduck",  "place": 1, "score": 3950, "holesWon": 9,  "holesDone": 42, "parDelta": -16,"knockouts": 52 },
        { "player": "jester",      "place": 2, "score": 3825, "holesWon": 10, "holesDone": 42, "parDelta": 11, "knockouts": 46 },
        { "player": "cunder",      "place": 3, "score": 3745, "holesWon": 7,  "holesDone": 40, "parDelta": 20, "knockouts": 100 },
        { "player": "sandman",     "place": 4, "score": 3560, "holesWon": 7,  "holesDone": 42, "parDelta": 4,  "knockouts": 70 },
        { "player": "rogue",       "place": 5, "score": 3510, "holesWon": 5,  "holesDone": 30, "parDelta": -3, "knockouts": 82 },
        { "player": "princegames", "place": 6, "score": 3500, "holesWon": 7,  "holesDone": 35, "parDelta": 8,  "knockouts": 127 }
      ],
      "note": "Toilet Duck finally grabbed his first gold of the season, and he did it with the best par in the lobby at minus sixteen and forty-two holes finished. Jester took second and led the board with ten holes won. Princegames racked up the most knockouts in the lobby, one hundred twenty-seven, and still landed dead last. Matticus and Hidden Plus sat this one out."
    },
    {
      "date": "Mon Oct 5",
      "label": "Night 16",
      "holes": 45,
      "results": [
        { "player": "cunder",      "place": 1, "score": 4205, "holesWon": 11, "holesDone": 43, "parDelta": 2,  "knockouts": 76 },
        { "player": "rogue",       "place": 2, "score": 4005, "holesWon": 10, "holesDone": 39, "parDelta": -9, "knockouts": 90 },
        { "player": "sandman",     "place": 3, "score": 3920, "holesWon": 11, "holesDone": 40, "parDelta": -9, "knockouts": 57 },
        { "player": "princegames", "place": 4, "score": 3885, "holesWon": 2,  "holesDone": 38, "parDelta": 12, "knockouts": 102 },
        { "player": "toiletduck",  "place": 5, "score": 3850, "holesWon": 5,  "holesDone": 38, "parDelta": -7, "knockouts": 70 },
        { "player": "jester",      "place": 6, "score": 3540, "holesWon": 6,  "holesDone": 35, "parDelta": 10, "knockouts": 73 }
      ],
      "note": "Cunder grabbed his third gold of the season with the most holes finished in the lobby, forty-three, and tied Sandman for the most holes won with eleven. Rogue and Sandman both hit minus nine on par, the best in the lobby, and landed second and third. Princegames had the most knockouts, one hundred two, on just two holes won. Jester anchored the board. Matticus and Hidden Plus sat this one out."
    },
    {
      "date": "Mon Oct 12",
      "label": "Night 17",
      "holes": 45,
      "video": "https://youtu.be/udfMeyh1ZpE",
      "results": [
        { "player": "toiletduck",  "place": 1, "score": 3755, "holesWon": 6,  "holesDone": 38, "parDelta": 9,   "knockouts": 80 },
        { "player": "cunder",      "place": 2, "score": 3710, "holesWon": 10, "holesDone": 36, "parDelta": 12,  "knockouts": 104 },
        { "player": "matticus",    "place": 3, "score": 3655, "holesWon": 8,  "holesDone": 38, "parDelta": 10,  "knockouts": 114 },
        { "player": "princegames", "place": 4, "score": 3630, "holesWon": 4,  "holesDone": 39, "parDelta": 1,   "knockouts": 135 },
        { "player": "jester",      "place": 5, "score": 3470, "holesWon": 8,  "holesDone": 39, "parDelta": 27,  "knockouts": 77 },
        { "player": "rogue",       "place": 6, "score": 3330, "holesWon": 7,  "holesDone": 32, "parDelta": -12, "knockouts": 138 },
        { "player": "hiddenplus",  "place": 7, "score": 3185, "holesWon": 2,  "holesDone": 30, "parDelta": 77,  "knockouts": 45 }
      ],
      "note": "Toilet Duck picked up his second gold of the season, two weeks after his first. Cunder was right behind with the most holes won, ten, and Matticus came back from a two-night break to land on the podium. Rogue took the knockouts crown with 138 and the best par at minus twelve, and still only finished sixth. Hidden Plus rounded out the board. Sandman sat this one out."
    },
    {
      "date": "Mon Oct 19",
      "label": "Night 18",
      "course": "Timber",
      "par": 4,
      "holes": 45,
      "results": [
        { "player": "sandman",     "place": 1, "score": 4140, "holesWon": 14, "holesDone": 39, "parDelta": -7,  "knockouts": 74 },
        { "player": "jester",      "place": 2, "score": 3965, "holesWon": 11, "holesDone": 40, "parDelta": 3,   "knockouts": 57 },
        { "player": "rogue",       "place": 3, "score": 3805, "holesWon": 6,  "holesDone": 32, "parDelta": -13, "knockouts": 110 },
        { "player": "cunder",      "place": 4, "score": 3795, "holesWon": 9,  "holesDone": 36, "parDelta": -4,  "knockouts": 88 },
        { "player": "toiletduck",  "place": 5, "score": 3740, "holesWon": 4,  "holesDone": 38, "parDelta": 1,   "knockouts": 85 },
        { "player": "princegames", "place": 6, "score": 3635, "holesWon": 1,  "holesDone": 32, "parDelta": 7,   "knockouts": 153 }
      ],
      "note": "Sandman took his fifth gold of the season, the most of anyone, with a lobby-high fourteen holes won. Jester finished the most holes, forty, and settled for second. Rogue had the best par at minus thirteen and 110 knockouts but could only grab third. Princegames dropped 153 knockouts, the most in the lobby, on a single hole won and still finished last. Matticus and Hidden Plus sat this one out."
    },
    {
      "date": "Mon Oct 26",
      "label": "Night 19",
      "holes": 45,
      "image": "assets/img/nights/night-19.jpg",
      "videos": [
        { "label": "Matt POV",   "url": "https://youtu.be/CZvULhdPDE0" },
        { "label": "Cunder POV", "url": "https://www.youtube.com/watch?v=JVt3FyPQu7k" }
      ],
      "results": [
        { "player": "cunder",      "place": 1, "score": 3925, "holesWon": 10, "holesDone": 41, "parDelta": 4,   "knockouts": 81 },
        { "player": "princegames", "place": 2, "score": 3920, "holesWon": 5,  "holesDone": 40, "parDelta": -6,  "knockouts": 136 },
        { "player": "jester",      "place": 3, "score": 3705, "holesWon": 9,  "holesDone": 40, "parDelta": 18,  "knockouts": 94 },
        { "player": "rogue",       "place": 4, "score": 3665, "holesWon": 8,  "holesDone": 38, "parDelta": -3,  "knockouts": 96 },
        { "player": "sandman",     "place": 5, "score": 3590, "holesWon": 6,  "holesDone": 38, "parDelta": -5,  "knockouts": 76 },
        { "player": "toiletduck",  "place": 6, "score": 3535, "holesWon": 5,  "holesDone": 36, "parDelta": -10, "knockouts": 82 },
        { "player": "matticus",    "place": 7, "score": 3475, "holesWon": 2,  "holesDone": 20, "parDelta": 5,   "knockouts": 78 }
      ],
      "note": "Cunder slipped past Princegames in the final round and took the gold by five points, 3925 to 3920, his fourth of the season. Prince had the win sitting at the cup until a pack of players swarmed him with golf carts and he couldn't move his ball. He settled for second but still led the lobby with 136 knockouts. Cunder led in holes won and holes finished, and Toilet Duck had the best par at minus ten. Matticus joined around hole twenty and still landed seventh, so the demon is clearly just warming up. Hidden Plus sat this one out."
    },
    {
      "date": "Mon Nov 2",
      "label": "Night 20",
      "holes": 45,
      "videos": [
        { "label": "Matt POV", "url": "https://youtu.be/kEQ4SmtjGgE" },
        { "label": "PrinceGames POV", "url": "https://www.youtube.com/watch?v=aoSsmdmQn9M" }
      ],
      "results": [
        { "player": "matticus",    "place": 1, "score": 4070, "holesWon": 7,  "holesDone": 40, "parDelta": 19,  "knockouts": 132 },
        { "player": "princegames", "place": 2, "score": 3980, "holesWon": 5,  "holesDone": 40, "parDelta": 5,   "knockouts": 143 },
        { "player": "sandman",     "place": 3, "score": 3950, "holesWon": 10, "holesDone": 42, "parDelta": 14,  "knockouts": 102 },
        { "player": "cunder",      "place": 4, "score": 3890, "holesWon": 10, "holesDone": 41, "parDelta": 9,   "knockouts": 97 },
        { "player": "toiletduck",  "place": 5, "score": 3755, "holesWon": 5,  "holesDone": 40, "parDelta": -11, "knockouts": 70 },
        { "player": "jester",      "place": 6, "score": 3485, "holesWon": 6,  "holesDone": 39, "parDelta": 19,  "knockouts": 72 },
        { "player": "rogue",       "place": 7, "score": 3450, "holesWon": 2,  "holesDone": 31, "parDelta": -3,  "knockouts": 91 }
      ],
      "note": "The demon finally got his gold. Matticus took his first win of the season by ninety points, and he had help: Jester switched to full support mode for the last ten holes and escorted him home. Princegames and Cunder were relentless all night, with Prince finishing second on a lobby-high 143 knockouts. Cunder eased off near the end, but the mental warfare never stopped, a nonstop review of Matticus's playstyle that did not exactly work. Sandman got sneaky in the closing holes, tied Cunder for the most holes won with ten, finished the most holes in the lobby, forty-two, and still only landed third. Toilet Duck had the best par at minus eleven. Hidden Plus sat this one out."
    },
    {
      "date": "Mon Nov 9",
      "label": "Night 21",
      "holes": 45,
      "image": "assets/img/nights/night-21.jpg",
      "videos": [
        { "label": "Matt POV",        "url": "https://youtu.be/eavDnrMMSvE" },
        { "label": "PrinceGames POV", "url": "https://youtu.be/zBkZ9E50a3g" }
      ],
      "results": [
        { "player": "sandman",     "place": 1, "score": 3840, "holesWon": 10, "holesDone": 41, "parDelta": 7,   "knockouts": 69 },
        { "player": "cunder",      "place": 1, "score": 3840, "holesWon": 10, "holesDone": 41, "parDelta": 27,  "knockouts": 93 },
        { "player": "rogue",       "place": 3, "score": 3755, "holesWon": 6,  "holesDone": 35, "parDelta": -13, "knockouts": 110 },
        { "player": "princegames", "place": 4, "score": 3750, "holesWon": 1,  "holesDone": 36, "parDelta": 2,   "knockouts": 147 },
        { "player": "jester",      "place": 5, "score": 3740, "holesWon": 11, "holesDone": 38, "parDelta": 28,  "knockouts": 79 },
        { "player": "toiletduck",  "place": 6, "score": 3695, "holesWon": 2,  "holesDone": 29, "parDelta": 12,  "knockouts": 91 },
        { "player": "matticus",    "place": 7, "score": 3510, "holesWon": 5,  "holesDone": 30, "parDelta": 7,   "knockouts": 125 }
      ],
      "note": "A first for the league: Sandman and Cunder tied for the gold at 3840 points, matching each other on ten holes won and forty-one holes finished. The duel could not be settled, so they share the top spot. The match got so crazy that people were legit leaving their ball behind just to cause violence, and the laser spawns felt way heavier than usual, with lasers everywhere. Jester won the most holes, eleven, and still finished fifth. Rogue brought the best par at minus thirteen and 110 knockouts, good for the bronze. Princegames led the lobby with 147 knockouts on a single hole won. Matticus, fresh off his first gold, landed last. Hidden Plus sat this one out."
    },
    {
      "date": "Mon Nov 16",
      "label": "Night 22",
      "holes": 45,
      "image": "assets/img/nights/night-22.jpg",
      "videos": [
        { "label": "PrinceGames POV", "url": "https://www.youtube.com/watch?v=xKJ0-BLfDzk" }
      ],
      "results": [
        { "player": "jester",      "place": 1, "score": 4170, "holesWon": 17, "holesDone": 43, "parDelta": 8,   "knockouts": 61 },
        { "player": "cunder",      "place": 2, "score": 4005, "holesWon": 7,  "holesDone": 43, "parDelta": 11,  "knockouts": 96 },
        { "player": "rogue",       "place": 3, "score": 3985, "holesWon": 5,  "holesDone": 36, "parDelta": -12, "knockouts": 126 },
        { "player": "toiletduck",  "place": 4, "score": 3970, "holesWon": 5,  "holesDone": 41, "parDelta": -1,  "knockouts": 76 },
        { "player": "sandman",     "place": 5, "score": 3900, "holesWon": 6,  "holesDone": 41, "parDelta": 13,  "knockouts": 93 },
        { "player": "princegames", "place": 6, "score": 3850, "holesWon": 1,  "holesDone": 36, "parDelta": 9,   "knockouts": 139 },
        { "player": "matticus",    "place": 7, "score": 3745, "holesWon": 4,  "holesDone": 26, "parDelta": 10,  "knockouts": 90 },
        { "player": "muffluvv",    "place": 8, "score": 1415, "holesWon": 0,  "holesDone": 16, "parDelta": 11,  "knockouts": 20 }
      ],
      "note": "Jester is back on top with 4170 points and a league record seventeen holes won, his fifth gold and his first since Night 13. Cunder took second after finishing the same forty-three holes. Rogue grabbed the bronze with the best par in the lobby at minus twelve. Princegames led everyone with 139 knockouts on a single hole won, which is becoming a lifestyle. Matticus landed last of the regulars. And a big welcome to MuffLuvv, Rogue's wife, who played her very first Monday and picked a heck of a night to start. Hidden Plus and Slack sat this one out."
    },
    {
      "date": "Mon Nov 23",
      "label": "Night 23",
      "holes": 45,
      "videos": [
        { "label": "PrinceGames POV", "url": "https://youtu.be/NgyOUztVtnM" }
      ],
      "results": [
        { "player": "sandman",     "place": 1, "score": 4350, "holesWon": 12, "holesDone": 42, "parDelta": -4,  "knockouts": 92 },
        { "player": "princegames", "place": 2, "score": 4130, "holesWon": 2,  "holesDone": 42, "parDelta": -6,  "knockouts": 124 },
        { "player": "jester",      "place": 3, "score": 4115, "holesWon": 14, "holesDone": 42, "parDelta": 17,  "knockouts": 77 },
        { "player": "cunder",      "place": 4, "score": 4035, "holesWon": 6,  "holesDone": 42, "parDelta": 10,  "knockouts": 111 },
        { "player": "rogue",       "place": 5, "score": 3985, "holesWon": 2,  "holesDone": 41, "parDelta": -19, "knockouts": 95 },
        { "player": "toiletduck",  "place": 6, "score": 3925, "holesWon": 9,  "holesDone": 39, "parDelta": 7,   "knockouts": 68 },
        { "player": "muffluvv",    "place": 7, "score": 2900, "holesWon": 0,  "holesDone": 25, "parDelta": -4,  "knockouts": 37 }
      ],
      "note": "Sandman is back on top with 4350 points, his seventh gold of the season and a quick follow-up to the shared crown on Night 21. Four players finished forty-two holes, so this one was decided by who actually won them. Princegames took second on only two holes won, but his 124 knockouts led the whole lobby. Jester won the most holes again with fourteen, then gave it back with a plus seventeen par and slid to third. Rogue brought a minus nineteen par, a new league record, and still landed fifth, which is a little rude. MuffLuvv came back for her second Monday and finished twenty-five holes. Matticus, Hidden Plus and Slack sat this one out."
    },
    {
      "date": "Mon Nov 30",
      "label": "Night 24",
      "holes": 45,
      "image": "assets/img/nights/night-24.png",
      "videos": [
        { "label": "PrinceGames POV", "url": "https://youtu.be/DqXrj9_3oiw" },
        { "label": "Cunder POV",      "url": "https://www.youtube.com/watch?v=YaYhEQu3lQQ" },
        { "label": "PrinceGames POV (HD)", "size": "11.7 GB", "url": "https://www.arcanesanctum.xyz/assets/VideoPage/2026-11-30%2021-33-38.mkv" }
      ],
      "results": [
        { "player": "sandman",     "place": 1, "score": 4295, "holesWon": 11, "holesDone": 44, "parDelta": 0,  "knockouts": 76 },
        { "player": "toiletduck",  "place": 2, "score": 4170, "holesWon": 9,  "holesDone": 41, "parDelta": 0,  "knockouts": 69 },
        { "player": "cunder",      "place": 3, "score": 4110, "holesWon": 5,  "holesDone": 38, "parDelta": 9,  "knockouts": 97 },
        { "player": "princegames", "place": 4, "score": 4065, "holesWon": 11, "holesDone": 40, "parDelta": -6, "knockouts": 106 },
        { "player": "jester",      "place": 5, "score": 3885, "holesWon": 9,  "holesDone": 40, "parDelta": 20, "knockouts": 73 },
        { "player": "bubbabutt",   "place": 6, "score": 1030, "holesWon": 0,  "holesDone": 8,  "parDelta": 6,  "knockouts": 25 }
      ],
      "note": "Sandman did it again with 4295 points, his eighth gold of the season and his third in the last four Mondays. By Princegames' count he held the lead until hole 32, when the lobby hard targeted him to pull it away, and Sandman did not get fully clear until around holes 42 and 43. Princegames still tied for the most holes won with eleven, brought the best par at minus six and the most knockouts with 106, and landed fourth anyway, which is just rude. Toilet Duck grabbed second and Cunder took third after what he called a wild finish. Bubba Butt joined the lobby for the first time and played eight holes. Rogue, Matticus, MuffLuvv, Hidden Plus and Slack sat this one out."
    },
    {
      "date": "Mon Dec 7",
      "label": "Night 25",
      "holes": 33,
      "image": "assets/img/nights/night-25.png",
      "videos": [
        { "label": "PrinceGames POV (HD)", "size": "11.7 GB", "url": "https://www.arcanesanctum.xyz/assets/VideoPage/2026-12-07%2021-31-56.mkv" }
      ],
      "results": [
        { "player": "jester",      "place": 1, "score": 3000, "holesWon": 11, "holesDone": 32, "parDelta": 20, "knockouts": 44 },
        { "player": "toiletduck",  "place": 2, "score": 2995, "holesWon": 5,  "holesDone": 28, "parDelta": -6, "knockouts": 53 },
        { "player": "princegames", "place": 3, "score": 2905, "holesWon": 9,  "holesDone": 28, "parDelta": 8,  "knockouts": 68 },
        { "player": "sandman",     "place": 4, "score": 2855, "holesWon": 2,  "holesDone": 27, "parDelta": 0,  "knockouts": 122 },
        { "player": "cunder",      "place": 5, "score": 2765, "holesWon": 5,  "holesDone": 30, "parDelta": 21, "knockouts": 76 },
        { "player": "fcxshu123",   "place": 6, "score": 2490, "holesWon": 1,  "holesDone": 24, "parDelta": 32, "knockouts": 65 },
        { "player": "mrmeowgi",    "place": 7, "score": 2230, "holesWon": 0,  "holesDone": 20, "parDelta": 24, "knockouts": 42 },
        { "player": "bubbabutt",   "place": 8, "score": 535,  "holesWon": 0,  "holesDone": 3,  "parDelta": 3,  "knockouts": 57 }
      ],
      "note": "Jester takes it by FIVE points, 3000 to 2995, on a shorter 33 hole night. That is the exact margin Jester lost by back on Night 4, so call it even. Gold number six of the season, built on a night high eleven holes won and thirty-two finished. Toilet Duck had the best par at minus six and still came up five short, which is going to sting all week. Sandman landed 122 knockouts and finished fourth, so the violence was not the problem, or maybe it was exactly the problem. Big welcome to Fcxshu123 and Mr. Meowgi for jumping straight into the chaos, and respect to Bubba Butt for finishing three holes and still racking up 57 knockouts."
    }
  ]
}
```
