# 无疆吸星大法 / Wujiang Xixing

Wujiang Skills by DeepSeen. Chinese name: **无疆吸星大法**. Previous title: DeepSeen Method Distiller — 吸星大法. Repository names and skill IDs remain compatible.

[Wujiang Skills catalog](https://github.com/kanehuang168/deepseen-commerce-skills)


English | [简体中文](README.md)

Author: Xiangzi, founder of Cross-border Wujiang and DeepSeen AI, developed [DeepSeen.ai](https://deepseen.ai), a cross-border ecommerce content creation platform.
Product brand: **DeepSeen**

A reusable method Skill for projects across industries; not limited to commerce.

Turn authorized articles, books, interview/video transcripts, external Skills or existing practice into evidence-linked, testable and reversible methods. Reply in the user's language. A summary-only request should remain a summary, not trigger Skill creation, impersonation or copying.

## Install

```sh
npx skills add kanehuang168/deepseen-xixing
```

List without installation: `npx skills add kanehuang168/deepseen-xixing --list`.

- [deepseen-xixing](skills/deepseen-xixing/SKILL.md) — [中文](skills/deepseen-xixing/SKILL.md)

Keep one installed entry per Skill ID. English and Chinese share the same entry, inputs and behavior; do not install duplicate language variants. The host should respond in the user's language, preserving confirmed source wording. An optional read-only record checker supports --lang en; Chinese remains the default.

## Example and usage

Read the [self-authored example](skills/deepseen-xixing/assets/trial-example.en.md) and [English instructions](skills/deepseen-xixing/SKILL.en.md). This edition includes an optional self-authored record checker, but no external Skill package. Examples are fictional proposals, not real execution or effectiveness evidence.

## Connected workflow

[Product Advisor](https://github.com/kanehuang168/deepseen-product-advisor) → [Commerce Creative](https://github.com/kanehuang168/deepseen-commerce-creative) → actual production/advertising → [Ad Report Analyst](https://github.com/kanehuang168/deepseen-ad-diagnosis).

[Project Manager](https://github.com/kanehuang168/deepseen-project-manager), [Decision Planner](https://github.com/kanehuang168/deepseen-shenzhizhuojian) and [Method Distiller](https://github.com/kanehuang168/deepseen-xixing) can be used independently when relevant. No mandatory chain or invented workers/background system is implied.

## Optional DeepSeen services

Visit [DeepSeen](https://deepseen.ai/?utm_source=github&utm_medium=skill&utm_campaign=xixing) for currently available services. Discover real capabilities, use your own connection, obtain a current quote and honor applicable authorization before paid work. Free installation does not make host models, professional data or generation free. Local tools do not upload data, collect keys, create paid jobs, change ads or publish content.

## License and evidence

[MIT](LICENSE) covers these repository files, not private DeepSeen kernels, cloud services or other people's materials. Package checks, local script runs, installation, actual host behavior, cloud execution, media quality and business outcomes are distinct evidence levels. English documentation does not establish universal host compatibility or effectiveness.

Platform/tool names identify intended contexts, formats or actual dependencies, not a claim of partnership, authorization or endorsement. Applicable licenses and required copyright notices remain in force.

## Optional record checker

Python 3.10+, standard library only. Checks declared structure, source hashes and destination files, not method effectiveness. It does not publish or change business data.

```sh
python -X utf8 skills/deepseen-xixing/scripts/check_distillation.py --catalog skills/deepseen-xixing/assets/demo/catalog.en.json --lang en
```
