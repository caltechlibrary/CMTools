# Action Items

## Bugs

Found 2026-08-25 while bringing CMTools onto the decision-record process. None
are fixed yet; each names the record carrying the reasoning.

- [x] `test/editor_test.ts` imported `setObjectFromString` from
      `src/editor.ts`, but it moved to `src/codemeta_editor.ts` in the
      2025-07-30 code re-org, so the file had not type-checked since — and
      because Deno type-checks the whole suite before running any of it, that
      one stale import aborted every other test file. Fixed 2026-08-25 with a
      second import. See `decisions/` DR-0012.
- [x] `test/deno_tasks_test.ts` — two assertions expected the `gen-code` task
      to be `deno run --allow-read --allow-write ./cmt.ts <files>`; the code
      writes `cmt <files>`. The code was right and the tests were wrong:
      `./cmt.ts` does not exist in a consuming project. Assertions corrected
      2026-08-25. See DR-0013.
- [ ] `addDenoTasks()` generates `compile`, `build` and `dist_*` tasks that
      chain sub-tasks with `;`. POSIX `;` returns only the last command's
      status, so a failing `deno compile` mid-chain exits 0. CMTools propagates
      this failure-masking into every Deno project it initialises. See DR-0005.
- [ ] `generate_text.ts` still exports `denoTasksText` for a `deno-tasks.json`
      format. Its `<deno-permissions>` and `<prog_name>` placeholders are not
      Handlebars expressions, so they are never resolved. Dead since
      `addDenoTasks()` took over. See DR-0002.
- [x] `CHANGES.md` v0.0.44's "Fixed Handlebars escaping and shell injection
      risks" has no corresponding commit or code change because it did not come
      from one — the fix arrived in the dependencies via `deno update`.
      Resolved 2026-08-25, no action needed. Worth knowing generally: a
      dependency refresh is periodic maintenance here, so a `CHANGES.md` entry
      is not always traceable to a CMTools commit. Where a changelog line
      records a *security* fix that came in this way, naming the dependency
      would make it verifiable.

## Documentation drift

- [ ] `release_0.0.45_goals.md` documents the config file as JSON at
      `~/.config/cmtools/config.json`. What shipped is YAML with a merge-all
      walk from cwd to `$HOME`. See DR-0008.
- [ ] `bootstrapping_with_cmt.md` documents a `--deno` flag that no longer
      exists and an older `gen-code` shape (`deno task version.ts ; deno task
      about.md ; ...`). It also does not mention that generated projects need
      `cmt` on `PATH`. See DR-0013.
- [ ] `someday_maybe.md` lists `make.ps1` as "under consideration" and
      configuration file support as "prototype"; both shipped in v0.0.46.
- [ ] `CHANGES.md` has no v0.0.45 entry although `v0.0.45` is tagged. The
      v0.0.43, v0.0.43c, v0.0.43d and v0.0.44 entries are cumulative restatements
      of each other rather than per-release deltas.

## Next Steps (coming features)

- [ ] **A `cmt`-written file's header does not say which lifecycle it belongs
      to.** `cmt` has two kinds of output: files regenerated on demand from
      `codemeta.json` (`version.go`, `README.md`, `about.md`, `CITATION.cff`),
      where any edit is overwritten and that is the point; and files scaffolded
      once at project initialisation (`Makefile`, `website.mak`, `publish.*`,
      `release.*`, `page.tmpl`), which the project owns from then on and is
      expected to edit.

      Both get the same `# generated with CMTools <version> <hash>` header, so
      the file itself does not say which it is. A reader — or an agent — can
      reasonably read "generated" as "safe to regenerate" and destroy work.
      This happened on 2026-08-26 in `~/Laboratory/knowledge`, whose `Makefile`
      carries a hand-added `KB_TOPICS` variable and `kb-topics-help` target
      that generate one man page per CLI verb. It was nearly regenerated on the
      strength of the header alone, and the loss would have been quiet twice
      over: `MAN_PAGES_1` is a shell glob over the `.1.md` files that already
      exist, so `make man` would then have stopped producing verb pages and
      still reported success.

      Small fix: make the scaffolded-once header say so — something like
      `# scaffolded by CMTools <version> <hash>; owned by this project, not
      regenerated` — so the distinction travels with the file rather than
      living only in a workspace `CLAUDE.md`.

      (An earlier draft of this item asked for protected regions and a
      codemeta-driven extension point. Both were premature: they solve
      clobbering during repeated regeneration, which is not something `cmt`
      does to these files. The header wording is the real gap.)

- [ ] **The generated `website.mak` publishes every root Markdown file,
      including `TODO.md`.** `websiteMakefileText` in `src/generate_text.ts`
      sets `MD_PAGES = $(shell ls -1 *.md)` with no exclusions, so every
      Markdown file at the repository root becomes a website page. A `TODO.md`
      is an internal working document — unfixed bugs, half-formed feature
      requests, notes to self — and publishing it is rarely what the author
      intended.

      Found 2026-08-26 filing a feature request into
      `~/Laboratory/knowledge/TODO.md`: the file would have been rendered to
      `TODO.html` by `make website` and pushed live by `publish.bash`, with
      nothing in the build naming it.

      Suggested: give the generated `website.mak` a variable for the exclusion
      list, defaulting to `TODO.md`, and filter on it in pure make rather than
      a second `ls`:

      ```make
      # Internal notes, not website pages. Kept out of the build so they stay unpublished.
      NO_PUBLISH = TODO.md

      MD_PAGES = $(filter-out $(NO_PUBLISH),$(shell ls -1 *.md))

      HTML_PAGES = $(patsubst %.md,%.html,$(MD_PAGES))
      ```

      That is what was applied by hand in `~/Laboratory/knowledge` and dry-run
      verified (32 pandoc invocations, `TODO` absent from the plan). A variable
      rather than a hardcoded name because the next project will want a
      different file excluded, and a list is easier to extend than a pipeline.
      `denoMakefileText` carries a commented-out `grep -v 'nav.md'` on its own
      `HTML_PAGES` line, so per-project exclusions were contemplated once
      already and dropped.

      Scope: per the item above, `website.mak` is scaffolded once and owned by
      the project thereafter, so this only reaches newly initialised projects.
      Existing ones need the edit by hand — which is an argument for making the
      default right, since nobody revisits a build file that appears to work.

## Next session: cme interactive mode

## GitHub

- [ ] issue #8 release_notes.md
      It should be possible for cmt to update a release notes based on changes in the codemeta.json file using `.version`, `.releaseNotes`, `.dateModified` and `.datePublished`.  This would be helpful when automate release processes.
- [ ] issue #13 Add support for creating Web Component projects
      Web Components use a different installation workflow and would benefit from having their own flavor of project setup. The Makefile is much more minimal.  The installer.ps1, installer.sh are not needed since you'd use something like `deno add ...` to add them to a project. The publish.bash isn't needed as you'd use something like `deno publish` to publish to jsr.io.  An INSTALL.md would still be useful since it could explain the how to use the web components directly from the project's website (e.g. use the various links included in CodeMeta 3).
- [ ] issue #16 main.ts and helptext.ts
      These two files are becoming idiomatic in the TypeScript I am writing. It'd be nice to generate them with the basic template code ready to extend.
- [ ] issue #23 The lang option doesn't seem correct, maybe it should be project type?
      The types of files generated are impacted by both the language of implementation and the deployment context. Example JavaScript might be a target but how you install the package will very depending on if you're targeting browser only, Deno only or the browser and Deno.

      I can also see CMTools being used for documentation projects like a breamer presentation rendered with Pandoc. The `--lang` option doesn't seem a good fit there.

      As the number of generated files increases the transform.ts module is going to get long.  Maybe transform.ts holds the defaults then there is additional modules for project type, e.g. `transform_jsbrowser.ts`, `transform_pandoc.ts`.
- [ ] issue #24 Need to have CMTools generate files for a datasetd based project
      Building dataset based projects could benefit greatly by a using CMTools to bootstrap.  The codemeta.json file can provide the details of the specific versions required for Dataset, it could generate a default setups (e.g. setup.bash and setup.ps1). It could create a default YAML file for datasetd along with a skeleton htdocs tree. This could encourage the adoption of CMTools as well as Dataset for web application builds.
- [ ] issue #29 Configuration beyond codemeta.json
      Integrate CL-web-component elements in page.tmpl, page.hbs

      I'm adopting footer-global on my project documentation sites from CL-web-component. It'd be nice to update the page.tmpl, page.hbs generated files to reflect that but I am concerned about making CMTools too specific to DLD/Caltech Library. The easy way would be to introduce some configuration option. The problem is when I look at repositories I'm seeing lots of configuration files that ultimately need to be managed. That's a success problem.

      The deno-tasks.json generation faces a similar problem, it needs to know the executable and source file names to generate the cross compile statements needed to automate releasing software using Deno from a Makefile (or PowerShell script).

      An idea I've had is that configuration of CMTools is NOT a repository specific solution. CMTools could look to a configuration in the home directory that applies rules based on a repositories' group affiliation (e.g. caltechlbirary versus rsdoiel), specifics for a repos (e.g. CMTools has two executables, `cme` and `cmt`). This would be outside the repository to avoid cluttering things up.

      If I can identify that I am working on a group project (e.g. using Git's remote paths), I could maintain an association with templates. These could then determine what results page.tmpl or page.hbs (or deno-tasks.json) produce. This would involve a more elaborate installation process the first time CMTools was run. I would need to confirm that a single approach would work across macOS and Windows.

      More thought is needed before I start trying to plan a code solution.
- [ ] issue #31 helptext.ts, helptext.py and helptext.go
      I've adopted the practice of including my help text in a specific file to make it easier to manage.  These are very formulaic and would be nice to generate from `cmt`. The always have a `helpFmt` function and the `helpText` or similar constant holding the Pandoc man page friendly CommonMark markup.
- [ ] issue #33 search.md geneation improvements required.
      The configuration for PageFind needs to respect the relative path to where it is installed for linked content. This will let the PageFind work on an individual site on a development machine and when the website is published via GitHub.

      Here's an example script element.

      ```
      <script>
          window.addEventListener('DOMContentLoaded', (event) => {
              new PagefindUI({ 
                  element: "#search",
                  basePath: "./",
              });
          });
      </script>
      ```

      The second problem is that you should be able to link directly to a search result via the `q=` parameter. I need to integrate that into this JavaScript template.
- [ ] issue #34 Rename build.ps1 to make.ps1
      The build.ps1 script for building on Windows should  be renamed to make.ps1. It should also support the basic actions of build, install, website and release. 
- [ ] issue #35 Retire Project
      This project is no longer necessary. The codemeta.json spec is sufficiently handled by Claude Code and nolonger requires tooling to maintain. Additional it is language model systems like Claude Code and easily maintain version references and links in project documentation.

      The group has decided CMTools should not provide scaffolding so that removes any need for CMTools moving forward. My projects should start deprecating the use cmt tools in favor of language model harness maintain the specific details of versions and metadata.
