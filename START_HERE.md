# START HERE

Bu dosya Kurumsal AI Eğitim Platformu için güncel ana giriş noktasıdır.

## 1. Ürünün temel amacı

Platform yalnız eğitim atama, sınav puanı veya sertifika üretme sistemi değildir.

Temel ürün döngüsü:

`Source -> Training -> Assignment -> Learning -> Assessment -> Result -> Learning Objective Evidence -> Learning Insight -> Recommendation / Repeat -> Organization Learning Action`

Amaç, kurumun eğitim içeriği oluşturmasını ve çalışanlara sunmasını sağlarken **çalışanın gerçekten ne öğrendiğini**, hangi öğrenme hedeflerinde zorlandığını ve hangi aksiyonun alınması gerektiğini güvenilir evidence ile gösterebilmektir.

## 2. İlk sürümün ana kullanıcıları

- Tenant / Organization Admin
- Eğitmen / Content Author
- Reviewer
- Learner / Personel
- gerekli audit/operasyon rolleri

## 3. Ana ürün akışı

1. Tenant, kullanıcı ve gerekli organizasyon yapısı hazırlanır.
2. Kurumsal kaynak/material sisteme alınır ve provenance/evidence korunur.
3. Eğitmen Learning Objective ve eğitim içeriğini manuel veya kontrollü AI yardımıyla oluşturur.
4. AI çıktıları validation/evaluation ve gerektiğinde human review'dan geçer.
5. Eğitim immutable/versioned sınırla yayınlanır.
6. Organization / Company / Department / Group / Employee hedefleri deterministik biçimde çözülür ve eğitim atanır.
7. Learner eğitimi tüketir; progress/resume korunur.
8. Assessment server-authoritative attempt ve deterministic scoring ile tamamlanır.
9. Sonuçlar Learning Objective seviyesinde evidence üretir.
10. Yeterli evidence varsa bounded weak-area insight ve ilgili içerik önerisi üretilir; yetersiz evidence varsa sistem abstain eder.
11. Completion policy uygunsa sertifika üretilir.
12. Yönetici, gizlilik ve tenant sınırlarını koruyan toplulaştırılmış öğrenme sinyallerini görür.

## 4. V1 temel kararları

- AI-first, AI-dependent değildir.
- Kritik AI çıktıları kontrolsüz biçimde production'a yayınlanmaz.
- Multi-tenancy ve tenant isolation V1 hard gate'tir.
- Learning Objective, content -> question -> result -> insight zincirinin merkezindedir.
- Assessment state/scoring/completion server-authoritative'dir.
- Published/versioned ve historical evidence destructively overwrite edilmez.
- Employee ve User farklı kavramlardır.
- Organization Management'in V1 amacı eğitim hedefleme, authorization/history ve learning analytics bağlamını sağlamaktır; V1 full HRIS değildir.
- Responsive web V1'dir; native mobile Later'dır.

## 5. Güncel kanonik okuma sırası

### Ürün amacı ve kapsam
1. `docs/00-foundation/VISION.md`
2. `docs/00-foundation/SCOPE.md`
3. `docs/00-foundation/PROJECT_PRINCIPLES.md`
4. `docs/00-foundation/PROJECT_CONTEXT.md`

### Domain ve ürün davranışı
5. `docs/02-domain/DOMAIN_MAP.md`
6. `docs/02-domain/BOUNDED_CONTEXTS.md`
7. `docs/03-business-rules/CORE_BUSINESS_RULES.md`
8. `docs/04-access/ROLES_AND_PERMISSION_MATRIX.md`
9. `docs/05-flows/PRIMARY_USER_FLOWS.md`

### Mimari / backend / data
10. `docs/06-architecture/`
11. `docs/06-backend/`
12. `docs/07-data/`
13. `docs/07-ingestion/`
14. `docs/09-api/`
15. `docs/10-events/`
16. `docs/11-adr/`

### AI / authoring
17. `docs/08-ai/`
18. `docs/09-authoring/`
19. `evals/golden/`

### UI
20. `docs/12-ui/`
21. `ui-mockups/`

### Execution / quality / governance
22. `DESIGN_FREEZE_v1.md`
23. `docs/10-sprints/BACKEND_FIRST_SPRINT_ROADMAP_V1.md` — **canonical implementation order**
24. `docs/17-quality/`
25. `artifacts/ultef/`
26. `docs/13-governance/aegis-mur/` — AEGIS MUR mission recovery/governance overlay

`docs/18-sprints/SPRINT_ROADMAP_V1.md` historical/superseded bir roadmap'tir; yeni execution seçimi için kullanılmaz.

## 6. AEGIS MUR current state

Tracking epic: **#105 — V1 Mission Realignment & Recovery Gate**  
Whole-application debt loop: **#114 — L3 Whole-application debt closure loop**

Current verdict:

**M7 mission E2E evidence is green; L3 M00–M04 re-audit and M8 release hardening remain open.**

Verified phase state:
- **M0:** closed; Organization canonical work promoted to main by PR #108.
- **M1:** closed; audience → Learning Assignment transactional PostgreSQL qualification promoted by PR #108.
- **M7:** closed; browser-backed mission E2E merged through PR #147 / issue #136.
- **M8:** active; PR #149 remains open and the self-hosted runner plus final evidence gates are not yet satisfied.

Issues #107, #110 and #112 were closed with evidence comments on 2026-12-30. These are M0/M1 capability-phase issues; they do not close the separate L3 audit stages M00–M04 under #114. The #114 audit comments from 2026-09-23 record the earlier baseline as FAIL and must be re-audited against the post-repair main baseline. Parent #105 and whole-application loop #114 remain open.

The single V1 release baseline remains main. The former Organization canonical branch is now an integration-history reference, not an outstanding promotion target.

MUR recovery order:

`M0 Canonical Truth`
→ `M1 Organization Audience → Learning Assignment`
→ `M2 Learner Core`
→ `M3 Assessment / Result / Certificate`
→ `M4 Objective Evidence`
→ `M5 Learning Insight / Recommendation`
→ `M6 Organization Learning Analytics`
→ `M7 Mission E2E — qualified`
→ `M8 Release Hardening — open`

Current M8 PR: [#149](https://github.com/necdetoskay/kurumsal-ai-egitim-platformu/pull/149). Its hosted CI is green, but the mandatory approved self-hosted runner and final evidence record remain outstanding. Main's current CI still uses `ubuntu-latest` and `pnpm install --no-frozen-lockfile`; PR #149 contains the lockfile/frozen-install work, but is not merged.

**M00 re-audit checkpoint — main@82146ffb (2026-12-30): FAIL/BLOCKED.** The production API now mounts Organization, audience, training, learner, assessment, insight and analytics routes; `apps/web/src/main.tsx` no longer contains `demoSession`/demo-user/demo-tenant; M7 browser E2E passed on PR #147 head `052fc109861a8f5046d036b114c55caa8e64ea56` (CI run #35854283148) and merged to main. However main CI still runs on `ubuntu-latest` and installs with `pnpm install --no-frozen-lockfile`. PR #149 contains a committed lockfile and frozen install, but remains unmerged and still uses a hosted runner. D005/D006 therefore remain unresolved on main. Do not advance the L3 audit to M01 until the M00 gate is resolved under #114.

The 2026-09-23 M00–M04 FAIL notes remain historical baseline evidence; the new checkpoint above supersedes their implementation observations but not their audit-stage outcome.

## 7. Çalışma ilkesi

Repo içindeki kanonik dokümantasyon ürün sözleşmesidir; fakat bir belgenin eski veya başka branch'te kalmış olması otomatik olarak güncel truth olduğu anlamına gelmez.

Kritik kararlar için kanıt zinciri:

`Purpose -> canonical docs -> issue -> PR -> target branch -> merge commit -> tests/runtime evidence -> declared V1 baseline`

Kod, issue veya branch bu zincirin dışında tek başına “V1 tamamlandı” kanıtı sayılmaz.
