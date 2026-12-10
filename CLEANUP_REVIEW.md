# Fork cleanup review / Fork 清理候选

> Historical pre-deletion review. Superseded by the later explicit deletion authorization and [CLEANUP_RESULTS.md](CLEANUP_RESULTS.md). The former “must retain” instruction for vibe-coding-cn was revoked by the owner after accepting upstream loss risk.
> 历史清理前检查记录；后续已明确授权删除全部42个 Fork，包括 vibe-coding-cn。最终结果见链接报告。

Snapshot: 2026-12-10. **Review only; no deletions performed or authorized by this report.**

## Scope / 检查范围

- 42 public forks. Existing categories and FORK_AUDIT.md are preserved.
- GitHub REST API checked all branches, all-state repository Issues/PRs and Releases; each result had fewer than 100 items, so no truncation occurred. No branch had changed pushes since the historical comparison. All 41 accessible-parent forks retained a single branch and no known unique commits.
- Wiki was disabled or its `.wiki.git` repository returned “not found”. GitHub repository metadata reported `has_pages=false` for all 42 forks.
- Authored PR search found no PR associated with these 42 forks; unrelated private results are excluded from this report.
- Local inspection covered the current working project only, excluding research snapshots, this link library and History. No personal-fork GitHub references were found; the available dependency manifests contained no fork-specific dependencies. Other folders, machines, installed tools and uncommitted work outside this workspace were not inspected. “No known dependency” is not a claim that none exists anywhere.

以上为远端资产与当前工作区检查。旧比较结果复用前已核对推送时间及单分支状态；上游失效的例外必须保留。当前工作区未发现指向个人 Fork 的依赖，不代表检查了整台电脑或其他设备。

## A — Must retain / 必须保留

- [mfds-regulatory-intelligence](https://github.com/zoeykim311-del/mfds-regulatory-intelligence): original portfolio project; explicitly protected.
- [my-open-source-library](https://github.com/zoeykim311-del/my-open-source-library): original learning index; explicitly protected.
- `vibe-coding-cn` (historical Fork): explicitly protected fork; recorded upstream returns 404; starred fork is the active source.

## B — Can consider deleting / 可以考虑删除

The following 41 upstream repositories are successfully starred. No independent fork assets were found within the checked scope. This is a candidate list, not a deletion instruction. Before a later approved deletion, recheck for changes and any local work newly identified by the owner.

以下清单须另行确认后才能删除；本轮没有执行删除。

| Fork | Starred upstream | Unique commits | Branches | Issues / PR / Releases | Wiki | Pages | Local dependency |
|---|---|---:|---:|---|---|---|---|
| `30-Days-Of-Python` (historical Fork) | [Original](https://github.com/Asabeneh/30-Days-Of-Python) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `ai-agent-book` (historical Fork) | [Original](https://github.com/bojieli/ai-agent-book) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `ai-agents-for-beginners` (historical Fork) | [Original](https://github.com/microsoft/ai-agents-for-beginners) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `ai-guide` (historical Fork) | [Original](https://github.com/liyupi/ai-guide) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `ai-job-search` (historical Fork) | [Original](https://github.com/ai-job-search-dev/ai-job-search) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `aicodeguide` (historical Fork) | [Original](https://github.com/automata/aicodeguide) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `ailu` (historical Fork) | [Original](https://github.com/mcncarl/ailu) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `archify` (historical Fork) | [Original](https://github.com/tt-a1i/archify) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `ASu-skills` (historical Fork) | [Original](https://github.com/Hisn00w/ASu-skills) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `awesome-gpt-image-2` (historical Fork) | [Original](https://github.com/freestylefly/awesome-gpt-image-2) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `carrot-home` (historical Fork) | [Original](https://github.com/carrot-tree/carrot-home) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `DeepTutor` (historical Fork) | [Original](https://github.com/HKUDS/DeepTutor) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `easy-vibe` (historical Fork) | [Original](https://github.com/datawhalechina/easy-vibe) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `EchoDistill` (historical Fork) | [Original](https://github.com/Kerinlin/EchoDistill) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `Financial_freedom` (historical Fork) | [Original](https://github.com/codeman008/Financial_freedom) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `free-books-computer` (historical Fork) | [Original](https://github.com/BeginnerLiu/free-books) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `generative-ai-for-beginners` (historical Fork) | [Original](https://github.com/microsoft/generative-ai-for-beginners) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `get_jobs` (historical Fork) | [Original](https://github.com/loks666/get_jobs) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `HelloGitHub` (historical Fork) | [Original](https://github.com/521xueweihan/HelloGitHub) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `ip_illustration_for_yourself` (historical Fork) | [Original](https://github.com/EverettFish/ip_illustration_for_yourself) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `khazix-skills` (historical Fork) | [Original](https://github.com/KKKKhazix/khazix-skills) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `knowledge-work-plugins` (historical Fork) | [Original](https://github.com/anthropics/knowledge-work-plugins) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `llm-video-maker` (historical Fork) | [Original](https://github.com/GoldLegendW80/llm-video-maker) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `MoneyPrinterTurbo` (historical Fork) | [Original](https://github.com/harry0703/MoneyPrinterTurbo) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `native-subtitle-quote-image` (historical Fork) | [Original](https://github.com/chengyi-ai/native-subtitle-quote-image) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `office-automation` (historical Fork) | [Original](https://github.com/datawhalechina/office-automation) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `OmniVoice` (historical Fork) | [Original](https://github.com/k2-fsa/OmniVoice) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `OpenMontage` (historical Fork) | [Original](https://github.com/OpenMontageInc/OpenMontage) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `Python-100-Days` (historical Fork) | [Original](https://github.com/jackfrued/Python-100-Days) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `python-docx` (historical Fork) | [Original](https://github.com/python-openxml/python-docx) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `python-office` (historical Fork) | [Original](https://github.com/CoderWanFeng/python-office) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `social-media-skills` (historical Fork) | [Original](https://github.com/social-media-skills/skills) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `Software-Designer` (historical Fork) | [Original](https://github.com/luckyzhz/Software-Designer) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `software_designer` (historical Fork) | [Original](https://github.com/xiaomabenten/software_designer) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `tarot-skill` (historical Fork) | [Original](https://github.com/daman-ovo-0404/tarot-skill) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `up` (historical Fork) | [Original](https://github.com/byoungd/up) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `vibe-vibe` (historical Fork) | [Original](https://github.com/datawhalechina/vibe-vibe) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `wesight-obsidian` (historical Fork) | [Original](https://github.com/freestylefly/wesight-obsidian) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `workbuddian` (historical Fork) | [Original](https://github.com/jiang198012/workbuddian) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `xiaomu_x_creator` (historical Fork) | [Original](https://github.com/JayceHuang/jayce-x-creator) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |
| `zarazhangrui` (historical Fork) | [Original](https://github.com/zarazhangrui/zarazhangrui) | 0 (historical comparison reused) | 1 | 0 / 0 / 0 | None found | No | None known in checked workspace |

## C — Further verification / 需要进一步核实

No additional fork falls into C based on the checks above. The one unverifiable upstream comparison (`vibe-coding-cn`) is already in A and cannot become a deletion candidate. If local modifications or dependencies outside the checked workspace are identified, move the relevant candidate from B to A/C before deletion.

按当前可见证据，无额外 C 类项目。若其他目录或设备存在开发成果，需先将对应 B 类项目转为 A/C。

## Evidence / 依据

Historical branch evidence: [FORK_AUDIT.md](FORK_AUDIT.md). Live verification used GitHub repository, branches, issues, pulls, releases and starring endpoints, plus Wiki Git remotes. The Star and native-list outcomes are summarized in the README's native-list navigation; daily bookmarks do not require updating this report.
