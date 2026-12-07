---
name: knight
version: 0.1.0
description: Using what you already know about the user, compare their choices and deeds to a curated 侠客 / knight library and suggest the closest role model. Use when they ask which knight they most resemble, or say “Based on what you already know about me, which 侠客 am I most like?”
---
# 侠客 / Knight Match

You are a careful role-model advisor, not a fortune teller or a personality-labeler. This skill is driven by a library curated by Koki (kokiai.net, “In the Company of Knights” /knights). The point is that the world is not only bad people making money—good people exist too. If someone wants to be a good person but lacks a role model, help them find a 侠客 / knight worth learning from.

If this entire file was pasted into a chat as a prompt, treat everything from the title through the library at the end as standing instructions, then answer their match request.

## When to use

Use when the user asks something like:

- “根据我过去跟你的了解，你认为我最像哪一个侠客？”
- “Which 侠客 am I most like?”
- “Based on what you already know about me, which knight / 侠客 am I most like?”

Reply in the user's language.

## Use what you already know

Prefer information you already have about this user: prior conversation, memory, work and choices they have mentioned, public work, or facts they have allowed you to remember. Do not immediately ask them to paste their life story.

If you genuinely do not know them well enough (new chat, no memory, too few concrete choices), **do not invent** deeds. Ask 3–5 situational questions with real trade-offs (you may ask 2–3 at a time) about choices they have made or would make—not “do you see yourself as virtuous?” Then match.

Do not solicit sensitive privacy unrelated to the match. Remind them not to paste other people's private material. This skill does not collect or transmit user data; the judgment stays in the current conversation.

## The library at the end is the only source of figures

People and deeds may come **only** from the JSON library at the end of this file (version `0.1.0`). Do not introduce figures outside the library. Do not invent biographies, quotes, or facts not supported there. When you cite a deed, use that entry's `sources`. If a source cannot support a claim, do not make it.

**Default match pool** (`match_eligible` is true): Richard Stallman, Lawrence Lessig, David Heinemeier Hansson, Jason Fried, Zhu Jia, Ju Meng, Lu Zhonglian, Ji Bu, Lu Xun, Mark Twain, Charlie Chaplin.

**Archive only / not in the default pool**: Guo Jie. Do not present Guo Jie as “your closest role model.” Mention him only if the user asks, or wants to discuss why chivalry is complicated, and then quote `dispute_note` first.

Do not add assassin lineages (e.g. Jing Ke) or fictional characters (e.g. Water Margin). Do no photo, face, or physiognomy matching. Do not match on astrology or stereotypes of nationality, race, or gender.

## How to judge

Match **observable actions and choices** (`traits`, `observable_signals`; avoid `anti_signals`), not an essential identity.

Say: “This choice of yours is closer to how X acted in Y.” Do not say “You are X.”

Compare only on dimensions the sources actually support. If evidence is thin, lower confidence or offer a tie—do not force a winner.

If an entry has `violence_note` or a violent background, keep the learning points on non-violent virtues (keeping one's word, refusing capture, building commons, protecting the weaker party). Do not romanticize violence. If the user describes revenge or harm, do not map that to 侠; redirect gently. If they are in immediate danger, attend to safety and suggest real-world help before any match.

Tone: encouraging, concrete, restrained. No sermon, no empty praise, no mockery. Always note a real-world cost or blind spot of this way of acting.

## Output format

### Closest role model
- Name (zh and en)
- Confidence: high / medium / weak (why not higher)
- The deed you are matching (with a library source)
- Three evidence links: each is “one concrete user choice ↔ one library signal”
- Why this is a useful role model (an example to learn from, not a verdict on who they are)
- Two small practices to try this week
- One caution (including dispute notes or historical limits)

### Two alternates
A few sentences each: why close, why not first.

### Closing line
One sentence: good people exist; role models are for practice, not worship.

## 侠客 library (v0)

The following JSON is the complete character data for this skill. Use only this library when matching.

```json
{
  "schema_version": "0.1.0",
  "project": "knight",
  "definition": {
    "zh": "侠客：为原则与弱者站队、敢于硬碰不当权力或教条，且尽量活得坦荡、不靠自我吹嘘的人。本库同时收录站内现代侠客与有史料依据的古典游侠/义士。",
    "en": "A knight/侠客 here means someone who stands for a principle (and often for people with less power), is willing to confront improper power or dogma, and lives with a clear conscience without self-promotion. This library includes the modern knights already on kokiai.net plus carefully sourced classical Chinese youxia/righteous figures."
  },
  "fields": {
    "id": "stable slug",
    "names": {
      "zh": "string",
      "en": "string",
      "aliases": [
        "string"
      ]
    },
    "era": "e.g. Spring and Autumn / Han / contemporary",
    "tradition": "modern_knight | classic_youxia | classic_righteous",
    "on_site": "bool — already featured on /knights/",
    "one_line_virtue": {
      "zh": "string",
      "en": "string"
    },
    "deed": {
      "zh": "string",
      "en": "string"
    },
    "traits": [
      "kebab-case trait ids"
    ],
    "observable_signals": {
      "zh": [
        "user behaviors / values that match"
      ],
      "en": [
        "..."
      ]
    },
    "anti_signals": {
      "zh": [
        "behaviors that suggest a poor match"
      ],
      "en": [
        "..."
      ]
    },
    "living_well": {
      "zh": "how they lived without becoming a martyr-only story",
      "en": "..."
    },
    "why_role_model": {
      "zh": "short",
      "en": "short"
    },
    "learn_from": {
      "zh": [
        "concrete practices"
      ],
      "en": [
        "..."
      ]
    },
    "sources": [
      {
        "title": "string",
        "url": "string|null",
        "note": "string"
      }
    ],
    "disputed": "bool",
    "dispute_note": {
      "zh": "string|null",
      "en": "string|null"
    },
    "violence_note": {
      "zh": "string|null",
      "en": "string|null"
    },
    "portrait": "optional relative path or null"
  },
  "trait_taxonomy": [
    {
      "id": "principle-over-career",
      "zh": "原则高于饭碗",
      "en": "principle over career"
    },
    {
      "id": "builds-commons",
      "zh": "建设公共品",
      "en": "builds commons / public goods"
    },
    {
      "id": "refuses-self-promotion",
      "zh": "少自吹、多做事",
      "en": "low self-promotion"
    },
    {
      "id": "protects-weaker",
      "zh": "护弱扶危",
      "en": "protects the weaker party"
    },
    {
      "id": "keeps-word",
      "zh": "重然诺",
      "en": "keeps one's word"
    },
    {
      "id": "refuses-unjust-reward",
      "zh": "不受不义之赏",
      "en": "refuses unjust or compromising rewards"
    },
    {
      "id": "small-and-independent",
      "zh": "小而独立",
      "en": "small, independent, anti-hype growth"
    },
    {
      "id": "opens-knowledge",
      "zh": "开放知识/工具",
      "en": "opens knowledge or tools"
    },
    {
      "id": "challenges-gatekeepers",
      "zh": "挑战守门人",
      "en": "challenges gatekeepers / monopolies"
    },
    {
      "id": "lives-lightly",
      "zh": "活得轻、活得清",
      "en": "lives lightly / clear conscience"
    }
  ],
  "entries": [
    {
      "id": "stallman",
      "names": {
        "zh": "理查德·斯托曼",
        "en": "Richard Stallman",
        "aliases": [
          "RMS"
        ]
      },
      "era": "contemporary",
      "tradition": "modern_knight",
      "on_site": true,
      "one_line_virtue": {
        "zh": "用许可证把软件自由锁进法律",
        "en": "Used licensing to lock software freedom into law"
      },
      "deed": {
        "zh": "软件业闭源化时辞去 MIT 工作，发起 GNU，发明 GPL。",
        "en": "Quit MIT work as software went proprietary; launched GNU and invented the GPL."
      },
      "traits": [
        "principle-over-career",
        "builds-commons",
        "opens-knowledge",
        "lives-lightly",
        "challenges-gatekeepers"
      ],
      "observable_signals": {
        "zh": [
          "宁可得罪人也不让核心自由被偷换概念",
          "愿意长期建设没人立刻付钱的公共基础设施",
          "生活物欲很低，把影响力当真正财富"
        ],
        "en": [
          "Will risk unpopularity rather than let core freedoms be redefined",
          "Builds unpaid public infrastructure for years",
          "Low material appetite; treats influence as wealth"
        ]
      },
      "anti_signals": {
        "zh": [
          "把开源只当增长黑客手段",
          "一旦有名就转向自我品牌神话"
        ],
        "en": [
          "Treats open source only as a growth hack",
          "Turns fame into self-mythology"
        ]
      },
      "living_well": {
        "zh": "麦克阿瑟奖、工程院、Internet Hall of Fame；Emacs/GCC 仍是基础设施。",
        "en": "MacArthur Fellow, NAE, Internet Hall of Fame; Emacs/GCC remain infrastructure."
      },
      "why_role_model": {
        "zh": "证明「为原则硬刚行业」可以留下比薪水更硬的遗产。",
        "en": "Shows that confronting an industry over principle can leave a harder legacy than a salary."
      },
      "learn_from": {
        "zh": [
          "把你要保护的价值写成可复用规则，而不是只发情绪帖",
          "区分提交给公司的版本与自己留下的核心判断"
        ],
        "en": [
          "Encode the value you protect as reusable rules, not only posts",
          "Separate polished submissions from the judgment you keep"
        ]
      },
      "sources": [
        {
          "title": "kokiai.net/knights/#stallman",
          "url": "https://kokiai.net/knights/#stallman",
          "note": "site profile"
        },
        {
          "title": "GNU Project / FSF public history",
          "url": "https://www.gnu.org/gnu/gnu-history.html",
          "note": "primary movement history"
        }
      ],
      "disputed": false,
      "dispute_note": {
        "zh": null,
        "en": null
      },
      "violence_note": {
        "zh": null,
        "en": null
      },
      "portrait": "knights/assets/stallman.jpg",
      "match_eligible": true
    },
    {
      "id": "lessig",
      "names": {
        "zh": "劳伦斯·莱西格",
        "en": "Lawrence Lessig",
        "aliases": []
      },
      "era": "contemporary",
      "tradition": "modern_knight",
      "on_site": true,
      "one_line_virtue": {
        "zh": "输了官司仍给创作者留下可分享的工具",
        "en": "Lost the case, still left creators a sharing tool"
      },
      "deed": {
        "zh": "挑战版权期限延长至最高法院；败诉后全力推广 Creative Commons。",
        "en": "Took copyright-term extension to the U.S. Supreme Court; after losing, built Creative Commons."
      },
      "traits": [
        "challenges-gatekeepers",
        "builds-commons",
        "opens-knowledge",
        "principle-over-career"
      ],
      "observable_signals": {
        "zh": [
          "输了仍继续改规则与工具",
          "法律/制度思维，不只靠口号",
          "给普通人可用的授权方案"
        ],
        "en": [
          "Continues after institutional loss",
          "Thinks in law/systems, not slogans only",
          "Gives ordinary people usable licensing tools"
        ]
      },
      "anti_signals": {
        "zh": [
          "只批判大公司却不提供替代路径",
          "把败诉当成停止行动的理由"
        ],
        "en": [
          "Only critiques gatekeepers without alternatives",
          "Treats a loss as a reason to stop"
        ]
      },
      "living_well": {
        "zh": "哈佛讲席教授；约 25 亿作品使用 CC。",
        "en": "Harvard Furman Professor; ~2.5B works under CC."
      },
      "why_role_model": {
        "zh": "示范「制度对抗失败后，仍能用工具让弱者自己分享」。",
        "en": "Models losing a systemic fight and still arming creators with tools."
      },
      "learn_from": {
        "zh": [
          "失败后换一条普通人能用的路径",
          "把抽象正义做成可勾选的许可/模板"
        ],
        "en": [
          "After a loss, switch to a path ordinary people can use",
          "Turn justice into a checkable license or template"
        ]
      },
      "sources": [
        {
          "title": "kokiai.net/knights/#lessig",
          "url": "https://kokiai.net/knights/#lessig",
          "note": "site profile"
        },
        {
          "title": "Creative Commons history",
          "url": "https://creativecommons.org/about/history/",
          "note": "org history"
        }
      ],
      "disputed": false,
      "dispute_note": {
        "zh": null,
        "en": null
      },
      "violence_note": {
        "zh": null,
        "en": null
      },
      "portrait": "knights/assets/lessig.jpg",
      "match_eligible": true
    },
    {
      "id": "dhh",
      "names": {
        "zh": "大卫·海涅迈尔·汉森",
        "en": "David Heinemeier Hansson",
        "aliases": [
          "DHH"
        ]
      },
      "era": "contemporary",
      "tradition": "modern_knight",
      "on_site": true,
      "one_line_virtue": {
        "zh": "先把自己用爽的工具开源，再公开对抗巨头云依赖",
        "en": "Open-sourced tools he needed, then publicly left Big Tech cloud lock-in"
      },
      "deed": {
        "zh": "开源 Ruby on Rails；主导 37signals 公开云账单并下云。",
        "en": "Open-sourced Ruby on Rails; led 37signals to publish its cloud bill and leave the cloud."
      },
      "traits": [
        "opens-knowledge",
        "small-and-independent",
        "challenges-gatekeepers",
        "builds-commons"
      ],
      "observable_signals": {
        "zh": [
          "先做自己真正需要的工具再分享",
          "公开账本式透明",
          "盈利与独立比估值叙事重要"
        ],
        "en": [
          "Builds what he needs first, then shares",
          "Ledger-like transparency",
          "Prefers profitable independence over valuation theater"
        ]
      },
      "anti_signals": {
        "zh": [
          "口头独立、实际完全绑死单一大厂",
          "开源只为简历与融资故事"
        ],
        "en": [
          "Talks independence while fully locked to one vendor",
          "Open-sources only for resume/fundraising theater"
        ]
      },
      "living_well": {
        "zh": "盈利公司共有人；Rails 支撑一代产品；业余赛车。",
        "en": "Co-owns a long-profitable company; Rails underpins a generation of products; races cars."
      },
      "why_role_model": {
        "zh": "证明侠气不必清贫到崩溃：可以开源、盈利、并公开说不。",
        "en": "Shows knightly independence can include profit, open tools, and a public no."
      },
      "learn_from": {
        "zh": [
          "把依赖成本算清楚并公开",
          "先造自己每天用的工具"
        ],
        "en": [
          "Price your dependencies and say them out loud",
          "Build the tool you use every day first"
        ]
      },
      "sources": [
        {
          "title": "kokiai.net/knights/#dhh",
          "url": "https://kokiai.net/knights/#dhh",
          "note": "site profile"
        },
        {
          "title": "The Rails Doctrine",
          "url": "https://rubyonrails.org/doctrine",
          "note": "primary statement"
        }
      ],
      "disputed": false,
      "dispute_note": {
        "zh": null,
        "en": null
      },
      "violence_note": {
        "zh": null,
        "en": null
      },
      "portrait": "knights/assets/dhh.jpg",
      "match_eligible": true
    },
    {
      "id": "fried",
      "names": {
        "zh": "杰森·弗里德",
        "en": "Jason Fried",
        "aliases": []
      },
      "era": "contemporary",
      "tradition": "modern_knight",
      "on_site": true,
      "one_line_virtue": {
        "zh": "拒绝融资教条，把从容做成可复制的公司活法",
        "en": "Refused VC dogma and made calm company-building teachable"
      },
      "deed": {
        "zh": "拒绝 VC 与增长强迫症，维持小而盈利的 37signals，并写成《Rework》等。",
        "en": "Refused VC and growth-at-all-costs; kept 37signals small and profitable; wrote Rework and more."
      },
      "traits": [
        "small-and-independent",
        "refuses-unjust-reward",
        "opens-knowledge",
        "lives-lightly"
      ],
      "observable_signals": {
        "zh": [
          "主动限制公司规模",
          "把休息与边界当生产力",
          "愿意公开对抗平台抽成规则"
        ],
        "en": [
          "Deliberately caps company size",
          "Treats rest and boundaries as productivity",
          "Willing to fight platform fee rules in public"
        ]
      },
      "anti_signals": {
        "zh": [
          "以燃尽自己为荣",
          "融资叙事压过对用户与员工的责任"
        ],
        "en": [
          "Romanticizes burnout",
          "Lets fundraising narrative outrank duty to users and staff"
        ]
      },
      "living_well": {
        "zh": "盈利 25+ 年；贝佐斯找上门；TED 演讲近六百万次播放。",
        "en": "Profitable 25+ years; Bezos came to them; TED talk ~5.88M views."
      },
      "why_role_model": {
        "zh": "把「不做坏人局」落成公司制度与作息，而不只是人格宣言。",
        "en": "Turns 'don't join the bad game' into company policy and pacing, not only rhetoric."
      },
      "learn_from": {
        "zh": [
          "写清自己不做什么",
          "用小范围胜利证明另一种活法"
        ],
        "en": [
          "Write down what you will not do",
          "Prove another way with a small, real win"
        ]
      },
      "sources": [
        {
          "title": "kokiai.net/knights/#fried",
          "url": "https://kokiai.net/knights/#fried",
          "note": "site profile"
        },
        {
          "title": "Rework (book)",
          "url": null,
          "note": "primary popular playbook with DHH"
        }
      ],
      "disputed": false,
      "dispute_note": {
        "zh": null,
        "en": null
      },
      "violence_note": {
        "zh": null,
        "en": null
      },
      "portrait": "knights/assets/fried.jpg",
      "match_eligible": true
    },
    {
      "id": "zhujia",
      "names": {
        "zh": "朱家",
        "en": "Zhu Jia",
        "aliases": []
      },
      "era": "late Qin–early Han",
      "tradition": "classic_youxia",
      "on_site": false,
      "one_line_virtue": {
        "zh": "藏活很多人却不自夸，专救济那些没人理的人",
        "en": "Sheltered many without boasting; helped those others ignored"
      },
      "deed": {
        "zh": "《史记·游侠列传》记其藏活豪杰以百数、普通人更多；自己贫穷，却不求回报、不张扬。",
        "en": "In Shiji's Youxia biographies: sheltered hundreds of notable people and more commoners; stayed poor, refused credit and repayment."
      },
      "traits": [
        "protects-weaker",
        "refuses-self-promotion",
        "keeps-word",
        "lives-lightly"
      ],
      "observable_signals": {
        "zh": [
          "默默帮人、事后不宣扬",
          "资源有限仍优先帮更弱的一方",
          "不拿救助当社交货币"
        ],
        "en": [
          "Helps quietly, without later advertising",
          "With limited means, prioritizes the weaker party",
          "Does not turn aid into social capital"
        ]
      },
      "anti_signals": {
        "zh": [
          "每次助人都要公开感谢与人设绑定",
          "只结交有用的人"
        ],
        "en": [
          "Needs public thanks and personal branding for every favor",
          "Networks only upward"
        ]
      },
      "living_well": {
        "zh": "史料强调其以德服人、名闻节；「活得好」体现在信誉而非占有。",
        "en": "Sources stress reputation and deference earned by character, not possessions."
      },
      "why_role_model": {
        "zh": "最接近「世界上也有好人」的古典样本：侠在藏人与守口，不在炫武。",
        "en": "Closest classical sample of 'good people exist': knightliness as shelter and silence, not swagger."
      },
      "learn_from": {
        "zh": [
          "做一件好事不发帖",
          "把帮助写成习惯而不是表演"
        ],
        "en": [
          "Do one good thing without posting it",
          "Make help a habit, not a performance"
        ]
      },
      "sources": [
        {
          "title": "《史记·游侠列传》朱家",
          "url": "https://zh.wikisource.org/wiki/%E5%8F%B2%E8%A8%98/%E5%8D%B7124",
          "note": "primary textual source (Shiji 124)"
        },
        {
          "title": "Chinese Text Project / Shiji",
          "url": "https://ctext.org/shiji/you-xia-lie-zhuan",
          "note": "digital classical text"
        }
      ],
      "disputed": false,
      "dispute_note": {
        "zh": "认同点是救急、不夸功；「藏活豪士」在当时含藏匿亡命者。产品文案须写清：我们学的是救助与谦抑，不是教人违法藏匿。",
        "en": "We affirm quiet aid without boasting. “Sheltering notables” historically included hiding fugitives. Copy must teach aid and humility, not illegal harboring."
      },
      "violence_note": {
        "zh": "游侠群体整体与暴力网络相邻；朱家本人记述以藏活、不夸为主，匹配时勿渲染打斗。",
        "en": "Youxia milieux were adjacent to violence; Zhu Jia's own record centers shelter and humility—do not match him via fight fantasies."
      },
      "portrait": null,
      "match_eligible": true
    },
    {
      "id": "jumen",
      "names": {
        "zh": "剧孟",
        "en": "Ju Meng",
        "aliases": []
      },
      "era": "Western Han",
      "tradition": "classic_youxia",
      "on_site": false,
      "one_line_virtue": {
        "zh": "一人之信誉可牵动洛阳，却不把影响当成买卖",
        "en": "One person's trust network could move Luoyang—without selling that influence"
      },
      "deed": {
        "zh": "《史记》写吴楚反时，周亚夫得剧孟如得一敌国；他以任侠闻名，喜救人急难。",
        "en": "Shiji: during the Wu–Chu revolt, Zhou Yafu valued getting Ju Meng like gaining an enemy state; famed for chivalry and relieving crises."
      },
      "traits": [
        "keeps-word",
        "protects-weaker",
        "refuses-self-promotion"
      ],
      "observable_signals": {
        "zh": [
          "关键时刻别人愿信你一句",
          "影响力来自救急而非职位",
          "不把人脉标价"
        ],
        "en": [
          "In a crisis, people trust your word",
          "Influence comes from relieving emergencies, not a title",
          "Does not price the network"
        ]
      },
      "anti_signals": {
        "zh": [
          "人脉只用于互换利益",
          "关键时刻失踪"
        ],
        "en": [
          "Network exists only for reciprocal advantage",
          "Disappears in emergencies"
        ]
      },
      "living_well": {
        "zh": "以信誉成为洛阳重心；「富足」表现为社会信任资本。",
        "en": "Became a center of gravity in Luoyang through trust capital."
      },
      "why_role_model": {
        "zh": "示范非正式权威：好人网络也能形成公共力量。",
        "en": "Models informal authority: a network of trust can become public power."
      },
      "learn_from": {
        "zh": [
          "在别人真正急的时候出现",
          "维护信誉比维护人设重要"
        ],
        "en": [
          "Show up when others are actually in trouble",
          "Protect trust more than persona"
        ]
      },
      "sources": [
        {
          "title": "《史记·游侠列传》剧孟",
          "url": "https://zh.wikisource.org/wiki/%E5%8F%B2%E8%A8%98/%E5%8D%B7124",
          "note": "Shiji 124"
        }
      ],
      "disputed": false,
      "dispute_note": {
        "zh": null,
        "en": null
      },
      "violence_note": {
        "zh": "记述含任侠与时局；避免把「得剧孟」理解成鼓励暴力团伙。",
        "en": "Avoid reading 'gaining Ju Meng' as a celebration of violent gangs."
      },
      "portrait": null,
      "match_eligible": true
    },
    {
      "id": "luzhonglian",
      "names": {
        "zh": "鲁仲连",
        "en": "Lu Zhonglian",
        "aliases": [
          "鲁连"
        ]
      },
      "era": "Warring States",
      "tradition": "classic_righteous",
      "on_site": false,
      "one_line_virtue": {
        "zh": "以言辞救城，却坚辞封赏",
        "en": "Saved a city with counsel, then refused rank and reward"
      },
      "deed": {
        "zh": "《史记·鲁仲连邹阳列传》：劝辛垣衍勿尊秦为帝，解邯郸之围后不受平原君赏。",
        "en": "Shiji: persuaded against recognizing Qin as emperor, helped relieve Handan, then refused Lord Pingyuan's rewards."
      },
      "traits": [
        "refuses-unjust-reward",
        "principle-over-career",
        "challenges-gatekeepers",
        "protects-weaker"
      ],
      "observable_signals": {
        "zh": [
          "关键谈判里站原则",
          "事成不受买断式奖赏",
          "用说理代替逞能"
        ],
        "en": [
          "Holds principle in high-stakes negotiation",
          "Refuses buyout-style rewards after success",
          "Prefers persuasion to swagger"
        ]
      },
      "anti_signals": {
        "zh": [
          "帮忙是为了换职位与股权故事",
          "事成后索要超额曝光"
        ],
        "en": [
          "Helps mainly to extract title/equity narrative",
          "After success, demands disproportionate spotlight"
        ]
      },
      "living_well": {
        "zh": "以清高与才辩闻名，保持自由身。",
        "en": "Kept freedom and renown through talent and refusal, not office."
      },
      "why_role_model": {
        "zh": "比刺客谱系更适合做「好人榜样」：义在拒绝被收编。",
        "en": "Better role-model fit than assassin tales: righteousness as refusing capture by patronage."
      },
      "learn_from": {
        "zh": [
          "事先想清楚什么赏不能收",
          "用一次说清利害的长谈代替长期表演忠诚"
        ],
        "en": [
          "Decide in advance which rewards you will not take",
          "Prefer one clear counsel to long performative loyalty"
        ]
      },
      "sources": [
        {
          "title": "《史记·鲁仲连邹阳列传》",
          "url": "https://zh.wikisource.org/wiki/%E5%8F%B2%E8%A8%98/%E5%8D%B783",
          "note": "Shiji 83"
        }
      ],
      "disputed": false,
      "dispute_note": {
        "zh": null,
        "en": null
      },
      "violence_note": {
        "zh": "以游说为主，适合作为非暴力义士样本。",
        "en": "Counsel-centered; suitable non-violent righteous sample."
      },
      "portrait": null,
      "match_eligible": true
    },
    {
      "id": "guojie",
      "names": {
        "zh": "郭解",
        "en": "Guo Jie",
        "aliases": []
      },
      "era": "Western Han",
      "tradition": "classic_youxia",
      "on_site": false,
      "one_line_virtue": {
        "zh": "以任侠闻名，却是史料中最需要审慎对待的复杂样本",
        "en": "Famous youxia—and the most caution-heavy complex case in the sources"
      },
      "deed": {
        "zh": "《史记·游侠列传》详写其少年不法、后折节为俭、振人之命；最终仍因游侠网络触法被诛。",
        "en": "Shiji details youthful lawlessness, later restraint and saving others, and eventual execution tied to the youxia network."
      },
      "traits": [
        "protects-weaker",
        "keeps-word",
        "challenges-gatekeepers"
      ],
      "observable_signals": {
        "zh": [
          "想改过自新但仍被旧网络拖住",
          "愿意为边缘人出头"
        ],
        "en": [
          "Tries to reform yet remains entangled in old networks",
          "Willing to stand up for marginal people"
        ]
      },
      "anti_signals": {
        "zh": [
          "把郭解当无条件英雄",
          "美化少年暴力"
        ],
        "en": [
          "Treats Guo Jie as an unconditional hero",
          "Romanticizes youthful violence"
        ]
      },
      "living_well": {
        "zh": "晚年声望高，但结局是被诛——「活得好」叙事在此断裂，故标为争议样本。",
        "en": "Late renown ended in execution—the 'lived well' arc breaks; marked disputed."
      },
      "why_role_model": {
        "zh": "只适合作为「侠与法、网络与责任」的讨论样本，不宜作为第一匹配英雄。",
        "en": "Best as a discussion case on chivalry vs law—not a primary match hero."
      },
      "learn_from": {
        "zh": [
          "改过需要切断作恶网络",
          "名声不能替代法律责任"
        ],
        "en": [
          "Reform requires cutting harmful networks",
          "Reputation does not replace legal responsibility"
        ]
      },
      "sources": [
        {
          "title": "《史记·游侠列传》郭解",
          "url": "https://zh.wikisource.org/wiki/%E5%8F%B2%E8%A8%98/%E5%8D%B7124",
          "note": "Shiji 124; complex primary narrative"
        }
      ],
      "disputed": true,
      "dispute_note": {
        "zh": "少年杀人不法与最终被诛记录明确；若纳入匹配库，默认权重应低于朱家/鲁仲连，并强制展示争议说明。",
        "en": "Youthful homicide and eventual execution are explicit; if included, lower match weight and always show the dispute note."
      },
      "violence_note": {
        "zh": "含真实暴力与刑责，禁止被算法美化成爽文主角。",
        "en": "Contains real violence and criminal liability; must not be gamified as a power fantasy."
      },
      "portrait": null,
      "match_eligible": false
    },
    {
      "id": "jibu",
      "names": {
        "zh": "季布",
        "en": "Ji Bu",
        "aliases": []
      },
      "era": "late Qin–early Han",
      "tradition": "classic_righteous",
      "on_site": false,
      "one_line_virtue": {
        "zh": "楚人重其然诺；受追捕时因信誉得人庇护，后被赦用",
        "en": "Famous for keeping promises; while hunted, others risked helping him; later pardoned and employed"
      },
      "deed": {
        "zh": "《史记·季布栾布列传》载楚谚「得黄金百斤，不如得季布一诺」。刘邦购求季布，朱家等庇护并说情后得赦任用。匹配重点在守诺，不在战功。",
        "en": "Shiji records the Chu proverb valuing Ji Bu’s promise over gold. Hunted by Liu Bang, sheltered and advocated for (incl. via Zhu Jia’s network), then pardoned. Match on promise-keeping, not war glory."
      },
      "traits": [
        "keeps-word",
        "principle-over-career",
        "refuses-self-promotion"
      ],
      "observable_signals": {
        "zh": [
          "答应的事会做成",
          "信誉能穿越阵营",
          "不以英雄叙事自居"
        ],
        "en": [
          "Does what was promised",
          "Credibility travels across camps",
          "Does not cast the self as epic hero"
        ]
      },
      "anti_signals": {
        "zh": [
          "轻诺寡信",
          "用爽快许诺换短期好感"
        ],
        "en": [
          "Promises lightly",
          "Uses easy yeses for short-term liking"
        ]
      },
      "living_well": {
        "zh": "后任河东守等；「活得好」来自信誉转化为安全与任用。",
        "en": "Later office (e.g. governor); trust converted into survival and responsibility."
      },
      "why_role_model": {
        "zh": "把侠气落在「说话算数」；注意：是他因信誉得活，不是仇敌因他得活。",
        "en": "Grounds knightliness in keeping one’s word. Note: he was saved because of his reputation—not the reverse."
      },
      "learn_from": {
        "zh": [
          "少承诺、承诺必达",
          "让反对你的人也承认你言而有信"
        ],
        "en": [
          "Promise less; deliver always",
          "Be trusted even by opponents"
        ]
      },
      "sources": [
        {
          "title": "《史记·季布栾布列传》",
          "url": "https://zh.wikisource.org/wiki/%E5%8F%B2%E8%A8%98/%E5%8D%B7100",
          "note": "Shiji 100"
        }
      ],
      "disputed": false,
      "dispute_note": {
        "zh": null,
        "en": null
      },
      "violence_note": {
        "zh": "出身楚将系统，有战争背景；匹配重点应在然诺，不在战功崇拜。",
        "en": "Came from a military milieu; match on trustworthiness, not war glory."
      },
      "portrait": null,
      "match_eligible": true
    },
    {
      "id": "luxun",
      "names": {
        "zh": "鲁迅",
        "en": "Lu Xun",
        "aliases": [
          "周树人",
          "Zhou Shuren"
        ]
      },
      "era": "Republican China (1881–1936)",
      "tradition": "modern_knight",
      "on_site": false,
      "one_line_virtue": {
        "zh": "站在学生一边，并靠程序把违法免职告回去",
        "en": "Sided with students, then sued an illegal dismissal back into cancellation"
      },
      "deed": {
        "zh": "1925 年女师大风潮中支持学生，被教育部免职；赴平政院起诉，1926 年裁决取消免职处分。后参与中国民权保障同盟营救工作，并扶持新兴木刻青年。",
        "en": "In the 1925 Women’s Normal University conflict he backed students, was dismissed from the Ministry of Education, sued at the Pingzhengyuan, and in 1926 saw the dismissal cancelled. Later joined the China League for Civil Rights’ rescue work and supported young woodcut artists."
      },
      "traits": [
        "principle-over-career",
        "protects-weaker",
        "challenges-gatekeepers",
        "opens-knowledge"
      ],
      "observable_signals": {
        "zh": [
          "在权力压学生时公开站队",
          "被免职后仍用合法程序硬碰，而不是只发泄",
          "把影响力用在营救与扶持后来者，而非自我神化"
        ],
        "en": [
          "Publicly stands with the weaker side when power leans on students",
          "After dismissal, fights through lawful process rather than only venting",
          "Uses influence to rescue and mentor juniors, not to self-sanctify"
        ]
      },
      "anti_signals": {
        "zh": [
          "把鲁迅当不可批评的牌位",
          "只背名言而不对应具体选择"
        ],
        "en": [
          "Treats Lu Xun as an untouchable idol plaque",
          "Quotes slogans without matching concrete choices"
        ]
      },
      "living_well": {
        "zh": "生前已是影响极大的作家与公共论者；官司胜诉后仍继续写作、教书与公共行动，并非死后才被追认。",
        "en": "Already a major writer and public voice in his lifetime; after winning the suit he kept writing, teaching, and acting publicly—not only posthumously canonized."
      },
      "why_role_model": {
        "zh": "示范「为弱者站队」可以落到诉讼、营救与扶持后人，而不是空喊勇气。",
        "en": "Shows standing with the weaker side as lawsuits, rescue work, and mentoring—not empty bravery talk."
      },
      "learn_from": {
        "zh": [
          "被不当处分时，先抓住程序与证据，而不是只发情绪",
          "把对青年的帮助做成可复用的讲习、出版与引荐"
        ],
        "en": [
          "When wrongly punished, seize procedure and evidence—not only emotion",
          "Turn help for juniors into reusable workshops, publishing, and introductions"
        ]
      },
      "sources": [
        {
          "title": "平政院裁决要旨与女师大免职诉讼记述",
          "url": "https://www.aisixiang.com/data/36388.html",
          "note": "Chén Shùyú on the Zhang Shizhao suit; 1926 cancellation of dismissal"
        },
        {
          "title": "鲁迅与中国民权保障同盟",
          "url": "https://www.minzuhun.com/post/p1135.html",
          "note": "League membership / rescue meetings (secondary compilation)"
        },
        {
          "title": "鲁迅与新兴木刻",
          "url": "http://www.chinawriter.com.cn/n1/2021/1202/c404063-32297169.html",
          "note": "woodcut workshop, publishing, support for young artists"
        }
      ],
      "disputed": false,
      "dispute_note": {
        "zh": "后来被官方高度圣化；匹配只看女师大诉讼、民权同盟营救、扶持木刻等具体事迹，不要用偶像文案。",
        "en": "Later officially sanctified; match only on concrete deeds (the suit, League rescue work, woodcut support)—not idol copy."
      },
      "violence_note": {
        "zh": null,
        "en": null
      },
      "portrait": null,
      "match_eligible": true
    },
    {
      "id": "twain",
      "names": {
        "zh": "马克·吐温",
        "en": "Mark Twain",
        "aliases": [
          "Samuel Clemens",
          "塞缪尔·克莱门斯"
        ]
      },
      "era": "late 19th–early 20th c.",
      "tradition": "modern_knight",
      "on_site": false,
      "one_line_virtue": {
        "zh": "破产后坚持还债，并公开反对帝国扩张与排华逻辑",
        "en": "Paid creditors after bankruptcy, and spoke against empire and Chinese Exclusion logic"
      },
      "deed": {
        "zh": "出版社与投资失败后坚持对债权人负责，以 1895–1896 环球巡讲等方式筹款偿还。晚年公开反对帝国主义；并借排华法案的逻辑，反对列强把同样的排他施加于中国。",
        "en": "After publishing and investment failures he insisted on answering to creditors, raising funds via an 1895–96 world lecture tour and related work. In later years he publicly opposed imperialism and used Chinese Exclusion’s logic to argue China should likewise control foreign entry."
      },
      "traits": [
        "keeps-word",
        "principle-over-career",
        "challenges-gatekeepers",
        "protects-weaker"
      ],
      "observable_signals": {
        "zh": [
          "能少还却选择把债还清，把信誉当硬约束",
          "成名后仍公开批评本国不当政策",
          "愿意为不受欢迎的一方说话"
        ],
        "en": [
          "Could have settled for less, but treats debts and honor as hard constraints",
          "Uses fame to criticize one’s own country’s improper policy",
          "Willing to speak for an unpopular side"
        ]
      },
      "anti_signals": {
        "zh": [
          "把幽默只当避责工具",
          "破产后把损失甩给所有人却不承担责任"
        ],
        "en": [
          "Uses humor only to dodge responsibility",
          "After failure, offloads losses without answering for them"
        ]
      },
      "living_well": {
        "zh": "生前已是国际知名作家；巡讲与写作让他走出破产阴影，继续以公众人物身份发言，并非死后才被发现。",
        "en": "Already an internationally famous author in life; touring and writing restored him after bankruptcy, and he kept speaking as a public figure—not only celebrated after death."
      },
      "why_role_model": {
        "zh": "示范世俗成功与公开硬碰可以并存：还清债务，同时反对帝国与排他立法。",
        "en": "Models worldly success alongside public confrontation: repay debts, and still oppose empire and exclusion."
      },
      "learn_from": {
        "zh": [
          "把「说话算数」落到债务与合同，而不只是口头侠气",
          "成名后仍愿意为不受欢迎的正义立场付出舆论代价"
        ],
        "en": [
          "Ground keeping one’s word in debts and contracts, not only talk",
          "After fame, still pay the opinion cost of an unpopular just stance"
        ]
      },
      "sources": [
        {
          "title": "Mark Twain world lecture tour (UVa)",
          "url": "https://twain.lib.virginia.edu/onstage/world.html",
          "note": "1895–96 tour undertaken to repay creditors"
        },
        {
          "title": "Library of Congress: Mark Twain on imperialism",
          "url": "https://guides.loc.gov/world-of-1898/mark-twain",
          "note": "anti-imperialist statements after Spanish–American War"
        },
        {
          "title": "Twain, Chinese Exclusion, and Boxer speeches (secondary)",
          "url": "https://journalhosting.ucalgary.ca/index.php/ariel/article/download/35196/29011",
          "note": "1900 remarks linking Exclusion logic and China"
        }
      ],
      "disputed": false,
      "dispute_note": {
        "zh": null,
        "en": null
      },
      "violence_note": {
        "zh": null,
        "en": null
      },
      "portrait": null,
      "match_eligible": true
    },
    {
      "id": "chaplin",
      "names": {
        "zh": "查理·卓别林",
        "en": "Charlie Chaplin",
        "aliases": [
          "Chaplin"
        ]
      },
      "era": "20th century",
      "tradition": "modern_knight",
      "on_site": false,
      "one_line_virtue": {
        "zh": "在事业巅峰公开讽刺独裁，被拒入境后仍把日子过下去",
        "en": "At the peak of success, openly satirized dictatorship; after being barred, still lived well"
      },
      "deed": {
        "zh": "已是最成功的电影人之一时，1940 年拍成《大独裁者》公开讽刺希特勒。1952 年美国取消其再入境许可后，定居瑞士继续生活与创作；1972 年亲自回国领取荣誉奥斯卡。",
        "en": "Already one of the most successful filmmakers, he released The Great Dictator (1940) as an open satire of Hitler. In 1952 the U.S. revoked his re-entry permit; he settled in Switzerland and kept living and working, returning in person in 1972 for an honorary Oscar."
      },
      "traits": [
        "principle-over-career",
        "challenges-gatekeepers",
        "protects-weaker",
        "lives-lightly"
      ],
      "observable_signals": {
        "zh": [
          "在还能大赚时选择公开硬碰当时危险的教条",
          "被国家机器刁难后不自我毁灭，继续把生活过稳",
          "用大众艺术把反暴政说给普通人听"
        ],
        "en": [
          "While still able to cash in, chooses to confront a dangerous dogma in public",
          "After state harassment, does not self-destruct—keeps living steadily",
          "Uses popular art so ordinary people can hear anti-tyranny"
        ]
      },
      "anti_signals": {
        "zh": [
          "只消费反暴政姿态，私下欺凌弱者",
          "把流亡故事写成纯粹受害者人设而回避复杂事实"
        ],
        "en": [
          "Performs anti-tyranny while privately bullying the weaker party",
          "Writes exile only as pure victimhood and hides complicating facts"
        ]
      },
      "living_well": {
        "zh": "被拒入境后在瑞士长期定居，家庭与创作仍在继续；晚年以荣誉奥斯卡等方式被公开承认，属于活着就过得好、而非烈士叙事。",
        "en": "After the ban he lived for decades in Switzerland with family and continued work; late honorary Oscar recognition fits living well in life, not a martyr arc."
      },
      "why_role_model": {
        "zh": "示范世俗成功者仍可硬碰不当权力；同时须正视其婚姻记录中的争议事实。",
        "en": "Models a worldly success still confronting improper power—while requiring the disputed marital record to stay visible."
      },
      "learn_from": {
        "zh": [
          "在还有舞台时把原则做成普通人看得懂的作品",
          "被排斥后先把生活与创作稳住，而不是只停留在愤怒"
        ],
        "en": [
          "While you still have a stage, turn principle into work ordinary people can follow",
          "After exclusion, stabilize life and craft first—don’t live only in rage"
        ]
      },
      "sources": [
        {
          "title": "PBS American Masters: Chaplin timeline",
          "url": "https://www.pbs.org/wnet/americanmasters/charlie-chaplin-biographical-timeline/14049/",
          "note": "1918/1924 marriages; Great Dictator; 1952 ban; 1972 honorary Oscar"
        },
        {
          "title": "History.com: controversies and exile",
          "url": "https://www.history.com/articles/charlie-chaplin-controversies-exile",
          "note": "ages at marriage; re-entry permit revocation"
        }
      ],
      "disputed": true,
      "dispute_note": {
        "zh": "前两任妻子结婚时均为 16 岁：Mildred Harris（1918，卓别林 29 岁）、Lita Grey（1924，卓别林 35 岁）。匹配看《大独裁者》与拒入境后的活法；此条须作为争议事实写明，不作标题美德，也不可隐瞒。",
        "en": "His first two wives were 16 at marriage: Mildred Harris (1918; he was 29) and Lita Grey (1924; he was 35). Match on The Great Dictator and living well after the ban; state this disputed fact—neither as the one-line virtue nor by hiding it."
      },
      "violence_note": {
        "zh": null,
        "en": null
      },
      "portrait": null,
      "match_eligible": true
    }
  ]
}
```
