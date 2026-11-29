# GapCode conversation

## User

Inspect the current prompt-picker implementation and propose a concrete, minimal design for per-project source manifests. Do not edit any files in this step.

Context and constraints:
- A project root is currently discovered by the presence of FILEPATH.md. Preserve that rule exactly: neither the new manifest nor any additional source may discover a root.
- FILEPATH.md is the existing primary source. Theory_Guide_Sections.md may be an additional source within a selected root.
- The proposed per-root manifest filename is .prompt_sources.json.
- Do not read, edit, or update any README or README.md file. Do not edit AGENTS.md.
- Do not assume FILEPATH.md is one-item-per-line or assume specific columns in Theory_Guide_Sections.md. Inspect the actual parsing and selection code and representative source files, where available.
- Preserve the current Target/Reference selection behavior, Enter confirmation, Done visibility rules, and existing navigation.

Report:
1. The exact modules and functions responsible for root discovery, FILEPATH.md parsing, Theory Guide section selection, source selection, prompt generation, and root-picker rendering.
2. The actual supported structure of each existing source, including how a selected item is currently represented in the final prompt.
3. A proposed normalized Source and SourceItem contract, with stable IDs, display labels, origin/locator information, role eligibility, and an explicit prompt-reference representation. Do not assume full source text should be copied into prompts.
4. A minimal, versioned .prompt_sources.json schema for additional per-root sources, including path, display name, parser type/options, and allowed roles. Explain validation, relative-path handling, missing files, duplicate IDs, and backward compatibility.
5. Which parser types are justified by the formats actually present. Reuse the existing FILEPATH.md behavior rather than replacing its parser based on a guess.
6. A scoped implementation plan for the next two coding steps, the tests required, and any decisions that genuinely require my input.

Keep this an inspection/design task. Do not implement or alter documentation.

## Assistant

I’ll trace the picker’s root discovery, source parsing, selection flow, and prompt assembly, then inspect `FILEPATH.md` and any local theory-section index as source examples. I’ll keep this read-only and avoid README files and `AGENTS.md`.

## Activity

    $ rg -n --glob '!README*' --glob '!AGENTS.md' 'FILEPATH|Theory_Guide_Sections|project root|project_root|source chooser|Source|Done|target|reference' prompt_picker tests
    tests/test_picker_ui.py:108:            thread = threading.Thread(target=serve, daemon=True)
    tests/test_picker_ui.py:141:                    '1. Git', '2. AGENTS.md', '3. FILEPATH.md', '4. STATE.md',
    tests/test_picker_ui.py:197:                self.assertEqual(request_data['items'][1:3], ['2. AGENTS.md', '3. FILEPATH.md'])
    tests/test_picker_ui.py:201:                return '3. FILEPATH.md'
    tests/test_picker_ui.py:202:            if title == 'FILEPATH.md:':
    tests/test_picker_ui.py:208:        self.assertIn('FILEPATH.md:', [self.menu_title(item) for item in requests])
    tests/test_picker_ui.py:674:        groups = [('target', ['a.md', 'b.md']), ('source', ['c.md'])]
    tests/test_picker_ui.py:676:        self.assertEqual(summary, 'target: a.md, b.md; source: c.md')
    tests/test_picker_ui.py:720:    def run_flow(self, with_index, target, with_guide=True, action='7. Markdown'):
    tests/test_picker_ui.py:730:            (project / 'FILEPATH.md').write_text(
    tests/test_picker_ui.py:732:            (tool / 'FILEPATH.md').write_text('MD | Other | other.md\n')
    tests/test_picker_ui.py:734:                (project / 'Theory_Guide_Sections.md').write_text(
    tests/test_picker_ui.py:773:                        elif title == 'Select target type:':
    tests/test_picker_ui.py:774:                            if target == 'theory':
    tests/test_picker_ui.py:775:                                answer = 'Theory Guide Sections' if not selected_sources else 'Done'
    tests/test_picker_ui.py:776:                            elif target == 'multiple':
    tests/test_picker_ui.py:777:                                answer = 'Theory Guide Sections' if not selected_sources else 'Done'
    tests/test_picker_ui.py:778:                            elif target in ('theory_then_file', 'file_then_theory'):
    tests/test_picker_ui.py:779:                                sequence = (['Theory Guide Sections', 'FILEPATH.md files', 'Done']
    tests/test_picker_ui.py:780:                                            if target == 'theory_then_file' else
    tests/test_picker_ui.py:781:                                            ['FILEPATH.md files', 'Theory Guide Sections', 'Done'])
    tests/test_picker_ui.py:783:                            elif target in ('one_source', 'file'):
    tests/test_picker_ui.py:784:                                answer = 'FILEPATH.md files' if not selected_sources else 'Done'
    tests/test_picker_ui.py:785:                            elif target == 'file_repeat':
    tests/test_picker_ui.py:786:                                answer = 'FILEPATH.md files' if len(selected_sources) < 2 else 'Done'
    tests/test_picker_ui.py:788:                                answer = 'FILEPATH.md files'
    tests/test_picker_ui.py:789:                            if answer in ('Theory Guide Sections', 'FILEPATH.md files'):
    tests/test_picker_ui.py:791:                        elif title == 'Select section(s) or Done:':
    tests/test_picker_ui.py:792:                            answer = ('\n'.join(request['items']) if target == 'multiple' else
    tests/test_picker_ui.py:793:                                      '\n'.join(request['items']) if target == 'theory_then_file' else
    tests/test_picker_ui.py:810:                        elif title == 'Select target file or Done:':
    tests/test_picker_ui.py:812:                                      if target in ('theory_then_file', 'file_then_theory', 'one_source') else
    tests/test_picker_ui.py:821:            thread = threading.Thread(target=serve, daemon=True)
    tests/test_picker_ui.py:838:    def test_theory_target_opens_sections_without_file_selection(self):
    tests/test_picker_ui.py:842:                                  'Prompts:', 'Markdown:', 'Select target type:',
    tests/test_picker_ui.py:843:                                  'Select section(s) or Done:', 'Select target type:',
    tests/test_picker_ui.py:848:                             if 'Select target type:' in request['arguments'])
    tests/test_picker_ui.py:850:                         ['FILEPATH.md files', 'Theory Guide Sections', 'Done'])
    tests/test_picker_ui.py:852:                               if 'Select section(s) or Done:' in request['arguments'])
    tests/test_picker_ui.py:865:                self.assertEqual(any('Select target type:' in request['arguments'] for request in requests),
    tests/test_picker_ui.py:868:                                    if 'Select target file or Done:' in request['arguments'])
    tests/test_picker_ui.py:872:                self.assertNotIn('Selected target section(s)', output)
    tests/test_picker_ui.py:876:        self.assertTrue(any('Select target type:' in request['arguments'] for request in requests))
    tests/test_picker_ui.py:888:        self.assertEqual(titles.count('Select target type:'), 3)
    tests/test_picker_ui.py:889:        self.assertLess(titles.index('Select section(s) or Done:'),
    tests/test_picker_ui.py:906:        self.assertEqual(titles.count('Select target type:'), 2)
    tests/test_picker_ui.py:907:        self.assertLess(titles.index('Select target file or Done:'),
    tests/test_picker_ui.py:915:    def test_untargeted_prompt_skips_target_choice(self):
    tests/test_picker_ui.py:917:        self.assertFalse(any('Select target type:' in request['arguments'] for request in requests))
    tests/test_picker_ui.py:918:        self.assertNotIn('Selected target section(s)', output)
    tests/test_picker_ui.py:944:                (root / 'FILEPATH.md').write_text(self.inventory)
    tests/test_picker_ui.py:982:                        elif title == 'Action for target:':
    tests/test_picker_ui.py:999:                        elif title == 'Select targets type:':
    tests/test_picker_ui.py:1000:                            answer = 'FILEPATH.md files' if group_number == 0 else 'Done'
    tests/test_picker_ui.py:1003:                        elif title.startswith('Select targets file or Done:'):
    tests/test_picker_ui.py:1006:                        elif title.startswith('Select target file or Done:'):
    tests/test_picker_ui.py:1009:                        elif title.startswith('Select source file or Done:'):
    tests/test_picker_ui.py:1021:            thread = threading.Thread(target=serve, daemon=True)
    tests/test_picker_ui.py:1104:        target_heading = 'Target Entities — To Be Updated'
    tests/test_picker_ui.py:1105:        reference_heading = 'Reference Entities — Read-Only'
    tests/test_picker_ui.py:1106:        self.assertIn(target_heading, output)
    tests/test_picker_ui.py:1107:        self.assertIn(reference_heading, output)
    tests/test_picker_ui.py:1108:        self.assertLess(output.index(target_heading), output.index(reference_heading))
    tests/test_picker_ui.py:1109:        target_block = output.split(target_heading, 1)[1].split(reference_heading, 1)[0]
    tests/test_picker_ui.py:1110:        reference_block = output.split(reference_heading, 1)[1].split(
    tests/test_picker_ui.py:1112:        return target_block, reference_block
    tests/test_picker_ui.py:1114:    def run_sync(self, target_choices, reference_choices, target_files=(),
    tests/test_picker_ui.py:1115:                 target_sections=(), reference_files=(), reference_sections=()):
    tests/test_picker_ui.py:1118:            (root / 'FILEPATH.md').write_text(
    tests/test_picker_ui.py:1121:            (root / 'Theory_Guide_Sections.md').write_text(
    tests/test_picker_ui.py:1144:            state = {'stage': '', 'target_index': 0, 'reference_index': 0, 'prompts': 0}
    tests/test_picker_ui.py:1170:                            state['stage'] = 'target'
    tests/test_picker_ui.py:1171:                            answer = target_choices[state['target_index']]
    tests/test_picker_ui.py:1172:                            state['target_index'] += 1
    tests/test_picker_ui.py:1174:                            state['stage'] = 'reference'
    tests/test_picker_ui.py:1175:                            answer = reference_choices[state['reference_index']]
    tests/test_picker_ui.py:1176:                            state['reference_index'] += 1
    tests/test_picker_ui.py:1177:                        elif title == 'Select target file or Done:':
    tests/test_picker_ui.py:1178:                            answer = choose(request['items'], target_files)
    tests/test_picker_ui.py:1179:                        elif title == 'Select targets file or Done:':
    tests/test_picker_ui.py:1180:                            answer = choose(request['items'], target_files)
    tests/test_picker_ui.py:1181:                        elif title == 'Select reference file or Done:':
    tests/test_picker_ui.py:1182:                            answer = choose(request['items'], reference_files)
    tests/test_picker_ui.py:1183:                        elif title == 'Select section(s) or Done:':
    tests/test_picker_ui.py:1184:                            needles = (target_sections if state['stage'] == 'target'
    tests/test_picker_ui.py:1185:                                       else reference_sections)
    tests/test_picker_ui.py:1196:            thread = threading.Thread(target=serve, daemon=True)
    tests/test_picker_ui.py:1213:    def test_target_file_then_reference_section(self):
    tests/test_picker_ui.py:1215:            ['FILEPATH.md files', 'Done'],
    tests/test_picker_ui.py:1216:            ['Theory Guide Sections', 'Done'],
    tests/test_picker_ui.py:1217:            target_files=['first.cpp'],
    tests/test_picker_ui.py:1218:            reference_sections=['Alpha'])
    tests/test_picker_ui.py:1219:        target_block, reference_block = self.prompt_blocks(output)
    tests/test_picker_ui.py:1220:        self.assertIn('first.cpp', target_block)
    tests/test_picker_ui.py:1221:        self.assertNotIn('Alpha', target_block)
    tests/test_picker_ui.py:1222:        self.assertIn('Heading: `Alpha`', reference_block)
    tests/test_picker_ui.py:1223:        self.assertIn('Level: `H2`', reference_block)
    tests/test_picker_ui.py:1224:        self.assertIn('Source file: `Theory_Guide.md`', reference_block)
    tests/test_picker_ui.py:1225:        self.assertIn('Anchor: `alpha`', reference_block)
    tests/test_picker_ui.py:1226:        self.assertNotIn('first.cpp', reference_block)
    tests/test_picker_ui.py:1227:        self.assertIn('Update the targets based on the references.', output)
    tests/test_picker_ui.py:1228:        self.assertIn('Never edit, rewrite, reformat, or otherwise modify any reference entity.',
    tests/test_picker_ui.py:1234:        target_choosers = self.chooser_requests(
    tests/test_picker_ui.py:1236:        self.assertNotIn('Done', target_choosers[0]['items'])
    tests/test_picker_ui.py:1237:        self.assertIn('Done', target_choosers[1]['items'])
    tests/test_picker_ui.py:1238:        reference_choosers = self.chooser_requests(
    tests/test_picker_ui.py:1240:        self.assertNotIn('Done', reference_choosers[0]['items'])
    tests/test_picker_ui.py:1241:        self.assertIn('Done', reference_choosers[1]['items'])
    tests/test_picker_ui.py:1242:        file_request = self.chooser_requests(requests, 'Select target file or Done:')[0]
    tests/test_picker_ui.py:1245:    def test_multiple_targets_then_multiple_references(self):
    tests/test_picker_ui.py:1247:            ['FILEPATH.md files', 'Theory Guide Sections', 'Done'],
    tests/test_picker_ui.py:1248:            ['FILEPATH.md files', 'Theory Guide Sections', 'Done'],
    tests/test_picker_ui.py:1249:            target_files=['first.cpp', 'second.cpp'],
    tests/test_picker_ui.py:1250:            target_sections=['Beta'],
    tests/test_picker_ui.py:1251:            reference_files=['second.cpp'],
    tests/test_picker_ui.py:1252:            reference_sections=['Alpha'])
    tests/test_picker_ui.py:1253:        target_block, reference_block = self.prompt_blocks(output)
    tests/test_picker_ui.py:1256:            self.assertIn(needle, target_block)
    tests/test_picker_ui.py:1257:        self.assertNotIn('Alpha', target_block)
    tests/test_picker_ui.py:1258:        self.assertIn('second.cpp', reference_block)
    tests/test_picker_ui.py:1259:        self.assertIn('Heading: `Alpha`', reference_block)
    tests/test_picker_ui.py:1260:        self.assertIn('Anchor: `alpha`', reference_block)
    tests/test_picker_ui.py:1261:        self.assertNotIn('Beta', reference_block)
    tests/test_picker_ui.py:1262:        self.assertNotIn('first.cpp', reference_block)
    tests/test_picker_ui.py:1264:        self.assertIn('If multiple targets or references are selected, preserve their associations',
    tests/test_picker_ui.py:1266:        self.assertIn('do not modify the overlapping reference content', output)
    tests/test_picker_ui.py:1267:        reference_file_request = self.chooser_requests(
    tests/test_picker_ui.py:1268:            requests, 'Select reference file or Done:')[0]
    tests/test_picker_ui.py:1269:        self.assertFalse(any('README' in item for item in reference_file_request['items']))
    tests/test_picker_ui.py:1271:    def test_empty_target_selection_cannot_proceed(self):
    tests/test_picker_ui.py:1272:        requests, output = self.run_sync([''], ['Theory Guide Sections', 'Done'])
    tests/test_picker_ui.py:1276:        target_choosers = self.chooser_requests(
    tests/test_picker_ui.py:1278:        self.assertNotIn('Done', target_choosers[0]['items'])
    tests/test_picker_ui.py:1280:    def test_empty_reference_selection_cannot_proceed(self):
    tests/test_picker_ui.py:1282:            ['FILEPATH.md files', 'Done'], [''],
    tests/test_picker_ui.py:1283:            target_files=['first.cpp'])
    tests/test_picker_ui.py:1287:        reference_choosers = self.chooser_requests(
    tests/test_picker_ui.py:1289:        self.assertNotIn('Done', reference_choosers[0]['items'])
    tests/test_picker_ui.py:1293:            ['FILEPATH.md files', 'Done'], ['Theory Guide Sections', 'Done'],
    tests/test_picker_ui.py:1294:            target_files=['first.cpp'], reference_sections=['Alpha'])
    tests/test_picker_ui.py:1296:            ['FILEPATH.md files', 'Done'], ['Theory Guide Sections', 'Done'],
    tests/test_picker_ui.py:1297:            target_files=['second.cpp'], reference_sections=['Beta'])
    tests/test_picker_ui.py:1298:        first_target, first_reference = self.prompt_blocks(first_output)
    tests/test_picker_ui.py:1299:        second_target, second_reference = self.prompt_blocks(second_output)
    tests/test_picker_ui.py:1300:        self.assertIn('first.cpp', first_target)
    tests/test_picker_ui.py:1301:        self.assertNotIn('second.cpp', first_target)
    tests/test_picker_ui.py:1302:        self.assertIn('Alpha', first_reference)
    tests/test_picker_ui.py:1303:        self.assertNotIn('Beta', first_reference)
    tests/test_picker_ui.py:1304:        self.assertIn('second.cpp', second_target)
    tests/test_picker_ui.py:1305:        self.assertNotIn('first.cpp', second_target)
    tests/test_picker_ui.py:1306:        self.assertIn('Beta', second_reference)
    tests/test_picker_ui.py:1307:        self.assertNotIn('Alpha', second_reference)
    tests/test_picker_gui.py:27:            (project / 'FILEPATH.md').write_text(
    tests/test_picker_gui.py:31:        project_roots = ()
    tests/test_picker_gui.py:33:            project_roots = (
    tests/test_picker_gui.py:37:        for name, available_root in project_roots:
    tests/test_picker_gui.py:38:            if not (available_root / 'FILEPATH.md').is_file():
    tests/test_picker_gui.py:41:                (available_root / 'FILEPATH.md').write_text(
    tests/test_picker_gui.py:175:        self.wait_menu('MENU 2 Action for target:', 1)
    tests/test_picker_gui.py:187:        self.wait_menu('MENU 2 Action for target:', 2)
    tests/test_picker_gui.py:191:        self.wait_menu('MENU 2 Action for target:', 3)
    tests/test_picker_gui.py:233:        self.wait_menu('MENU 4 Select target file or Done:', 1)
    tests/test_picker_gui.py:236:        # reveal/focus Done. Right alone must not commit the group.
    tests/test_picker_gui.py:245:        self.wait_menu('MENU 4 Select target file or Done:', 2)
    tests/test_picker_gui.py:258:        # highlight the last selected file so Right reveals and focuses Done.
    tests/test_picker_gui.py:267:        self.assertNotIn('Action for target:', self.log_path.read_text())
    tests/test_picker_gui.py:273:        self.assertIsNone(self.app.poll(), 'Right must reveal Done without committing')
    tests/test_picker_gui.py:280:        self.assertNotIn('Action for target:', log)
    tests/test_git_remove.py:19:        self.assertIn('select_prompt_target_files "remove"', body)
    tests/test_git_remove.py:20:        self.assertIn('target_paths=$(select_prompt_target_files "remove") || return 0', body)
    tests/test_git_remove.py:21:        self.assertIn('SELECTION_SUMMARY="remove (Group 1 of 1): $target_paths"', body)
    tests/test_git_remove.py:31:select_prompt_target_files() {{ printf '%s' "$SELECTION"; return "${{SELECT_STATUS:-0}}"; }}
    prompt_picker/picker_ui.py:125:    """Return the multi-select action for a key and its current focus target."""
    prompt_picker/picker_ui.py:167:            'targets': fields[5], 'target_source': fields[6],
    prompt_picker/picker_ui.py:168:            'references': fields[7], 'reference_source': fields[8],
    prompt_picker/picker_ui.py:172:            'default_targets': fields[13], 'default_target_source': fields[14],
    prompt_picker/picker_ui.py:173:            'default_references': fields[15], 'default_reference_source': fields[16],
    prompt_picker/picker_ui.py:213:            self.target = 0
    prompt_picker/picker_ui.py:316:            threading.Thread(target=self.serve, daemon=True).start()
    prompt_picker/picker_ui.py:323:        def start_worker(self, target):
    prompt_picker/picker_ui.py:326:            self.target = target
    prompt_picker/picker_ui.py:335:            threading.Thread(target=self.watch_worker, args=(generation, process), daemon=True).start()
    prompt_picker/picker_ui.py:367:                threading.Thread(target=self.receive, args=(conn,), daemon=True).start()
    prompt_picker/picker_ui.py:427:            if index < self.target:
    prompt_picker/picker_ui.py:715:            source_options = ('FILEPATH.md', 'Theory_Guide_Sections.md', 'Both')
    prompt_picker/picker_ui.py:716:            targets_check = Gtk.CheckButton(label='Has Targets?')
    prompt_picker/picker_ui.py:717:            targets_check.set_active(record['targets'] == 'Yes')
    prompt_picker/picker_ui.py:718:            target_source = Gtk.ComboBoxText()
    prompt_picker/picker_ui.py:720:                target_source.append_text(option)
    prompt_picker/picker_ui.py:721:            target_source.set_active(source_options.index(record['target_source'])
    prompt_picker/picker_ui.py:722:                                     if record['target_source'] in source_options else 0)
    prompt_picker/picker_ui.py:723:            target_row = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=10)
    prompt_picker/picker_ui.py:724:            target_row.pack_start(targets_check, False, False, 0)
    prompt_picker/picker_ui.py:725:            target_row.pack_start(target_source, True, True, 0)
    prompt_picker/picker_ui.py:727:            grid.attach(target_row, 1, 2, 1, 1)
    prompt_picker/picker_ui.py:728:            target_source.set_sensitive(targets_check.get_active())
    prompt_picker/picker_ui.py:729:            targets_check.connect('toggled',
    prompt_picker/picker_ui.py:730:                                  lambda check: target_source.set_sensitive(check.get_active()))
    prompt_picker/picker_ui.py:732:            references_check = Gtk.CheckButton(label='Has References?')
    prompt_picker/picker_ui.py:733:            references_check.set_active(record['references'] == 'Yes')
    prompt_picker/picker_ui.py:734:            reference_source = Gtk.ComboBoxText()
    prompt_picker/picker_ui.py:736:                reference_source.append_text(option)
    prompt_picker/picker_ui.py:737:            reference_source.set_active(source_options.index(record['reference_source'])
    prompt_picker/picker_ui.py:738:                                        if record['reference_source'] in source_options else 0)
    prompt_picker/picker_ui.py:739:            reference_row = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=10)
    prompt_picker/picker_ui.py:740:            reference_row.pack_start(references_check, False, False, 0)
    prompt_picker/picker_ui.py:741:            reference_row.pack_start(reference_source, True, True, 0)
    prompt_picker/picker_ui.py:743:            grid.attach(reference_row, 1, 3, 1, 1)
    prompt_picker/picker_ui.py:744:            reference_source.set_sensitive(references_check.get_active())
    prompt_picker/picker_ui.py:745:            references_check.connect('toggled',
    prompt_picker/picker_ui.py:746:                                     lambda check: reference_source.set_sensitive(check.get_active()))
    prompt_picker/picker_ui.py:766:            target_source.set_sensitive(targets_check.get_active())
    prompt_picker/picker_ui.py:767:            reference_source.set_sensitive(references_check.get_active())
    prompt_picker/picker_ui.py:773:                    targets_check.set_active(record['default_targets'] == 'Yes')
    prompt_picker/picker_ui.py:774:                    target_source.set_active(source_options.index(record['default_target_source'])
    prompt_picker/picker_ui.py:775:                                             if record['default_target_source'] in source_options else 0)
    prompt_picker/picker_ui.py:776:                    references_check.set_active(record['default_references'] == 'Yes')
    prompt_picker/picker_ui.py:777:                    reference_source.set_active(source_options.index(record['default_reference_source'])
    prompt_picker/picker_ui.py:778:                                                if record['default_reference_source'] in source_options else 0)
    prompt_picker/picker_ui.py:800:                                    targets_check.get_active() == (record['default_targets'] == 'Yes') and
    prompt_picker/picker_ui.py:801:                                    (target_source.get_active_text() if targets_check.get_active() else '-') == record['default_target_source'] and
    prompt_picker/picker_ui.py:802:                                    references_check.get_active() == (record['default_references'] == 'Yes') and
    prompt_picker/picker_ui.py:803:                                    (reference_source.get_active_text() if references_check.get_active() else '-') == record['default_reference_source'] and
    prompt_picker/picker_ui.py:808:                          'Yes' if targets_check.get_active() else 'No',
    prompt_picker/picker_ui.py:809:                          target_source.get_active_text() if targets_check.get_active() else '-',
    prompt_picker/picker_ui.py:810:                          'Yes' if references_check.get_active() else 'No',
    prompt_picker/picker_ui.py:811:                          reference_source.get_active_text() if references_check.get_active() else '-',
    prompt_picker/picker_ui.py:836:            self.done_button.set_label('Done')
    prompt_picker/picker_ui.py:837:            # Keep Done focusable even when the count is invalid so Enter can
    prompt_picker/prompt_picker.sh:7:TARGET_FILE="FILEPATH.md"
    prompt_picker/prompt_picker.sh:11:# Capture the target window once, before opening the persistent GTK window.
    prompt_picker/prompt_picker.sh:38:find_target_in_dir() {
    prompt_picker/prompt_picker.sh:55:search_pid_tree_for_targets() {
    prompt_picker/prompt_picker.sh:64:    find_target_in_dir "$cwd"
    prompt_picker/prompt_picker.sh:77:        search_pid_tree_for_targets "$child"
    prompt_picker/prompt_picker.sh:81:find_target_in_dir "$PWD"
    prompt_picker/prompt_picker.sh:84:    search_pid_tree_for_targets "$WINDOW_PID"
    prompt_picker/prompt_picker.sh:86:find_target_in_dir "$SCRIPT_DIR"
    prompt_picker/prompt_picker.sh:115:FILEPATH_PROMPTS_ACTION="3. FILEPATH.md"
    prompt_picker/prompt_picker.sh:185:Inspect workspace and update `FILEPATH.md` at project root using its embedded schema.
    prompt_picker/prompt_picker.sh:238:  - **Verification:** `make target` or g++ compile command
    prompt_picker/prompt_picker.sh:254:The project state file at the path STATE.md should comprehensively describe the current status of the project. It must enable an AI assistant to easily understand and provide insights regarding any changes or issues I might raise, minimizing the need to reference multiple files. The assistant should be well-informed about the governing rules of the project and my approach, allowing it to accurately anticipate potential problems.
    prompt_picker/prompt_picker.sh:266:Task: Parse `Theory_Guide.md` and generate a clean section index in `Theory_Guide_Sections.md`.
    prompt_picker/prompt_picker.sh:270:To feed section titles directly into an interactive CLI selection menu and prompt templates, I need a minimal, clean Markdown table in `Theory_Guide_Sections.md`.
    prompt_picker/prompt_picker.sh:273:1. Scan `Theory_Guide.md` located in the project root.
    prompt_picker/prompt_picker.sh:275:3. Write a clean Markdown table in `Theory_Guide_Sections.md` with only these columns:
    prompt_picker/prompt_picker.sh:281:Output the content directly to `Theory_Guide_Sections.md`.
    prompt_picker/prompt_picker.sh:287:Task: Incrementally synchronize `Theory_Guide_Sections.md` with recent changes in `Theory_Guide.md` using Git diff.
    prompt_picker/prompt_picker.sh:291:`Theory_Guide_Sections.md` is a simple 3-column table: Section Title, Level, Last Updated.
    prompt_picker/prompt_picker.sh:296:   - Before modifying anything, create a backup copy of `Theory_Guide_Sections.md` as `Theory_Guide_Sections.md.bak` in the same directory.
    prompt_picker/prompt_picker.sh:302:2. Apply targeted updates to `Theory_Guide_Sections.md`:
    prompt_picker/prompt_picker.sh:309:3. Save the updated table back to `Theory_Guide_Sections.md`. Ensure Markdown table alignment remains clean.
    prompt_picker/prompt_picker.sh:365:    local target_path
    prompt_picker/prompt_picker.sh:368:    while IFS= read -r target_path; do
    prompt_picker/prompt_picker.sh:369:        [[ -n "$target_path" ]] || continue
    prompt_picker/prompt_picker.sh:373:$target_path
    prompt_picker/prompt_picker.sh:375:Create a backup of the target file in the same directory, using the original filename with \`.bak\` appended.
    prompt_picker/prompt_picker.sh:377:The backup must be an exact, byte-for-byte copy of the target file. Do not edit, reformat, convert, or otherwise alter its contents. If a backup with that name already exists, overwrite it with the new backup.
    prompt_picker/prompt_picker.sh:379:Do not modify the target file or any other file. Afterward, confirm the backup’s path and that it was created successfully."
    prompt_picker/prompt_picker.sh:387:    local target_path
    prompt_picker/prompt_picker.sh:390:    while IFS= read -r target_path; do
    prompt_picker/prompt_picker.sh:391:        [[ -n "$target_path" ]] || continue
    prompt_picker/prompt_picker.sh:395:$target_path
    prompt_picker/prompt_picker.sh:397:Restore the target file from its existing backup by replacing the target file with the backup’s contents.
    prompt_picker/prompt_picker.sh:399:Use the backup file in the same directory, named by appending \`.bak\` to the target file’s original name. Replace the target file with an exact copy of the backup. Do not modify, reformat, or otherwise alter the contents.
    prompt_picker/prompt_picker.sh:401:Do not delete or modify the backup file. After restoring, confirm the target file’s path and that it was replaced successfully."
    prompt_picker/prompt_picker.sh:408:    local target_file="$1"
    prompt_picker/prompt_picker.sh:412:Apply the formatting rules in RULES_FILE to the selected targets. Change only formatting, not content.
    prompt_picker/prompt_picker.sh:419:2. Read each selected complete file target fully, if any. For selected Theory Guide sections, inspect only the selected section range(s) listed below. Find every place within those targets that breaks a rule in RULES_FILE.
    prompt_picker/prompt_picker.sh:422:5. Go through the checklist in RULES_FILE and confirm each item against the selected targets. Fix any item that still fails.
    prompt_picker/prompt_picker.sh:423:6. Edit selected targets directly. Do not print the file or the changes in the chat.
    prompt_picker/prompt_picker.sh:428:    if [[ -n "$target_file" ]]; then
    prompt_picker/prompt_picker.sh:429:        printf '%sTARGET_FILE(s): listed in the selected target files below%s' \
    prompt_picker/prompt_picker.sh:438:    local target_file="$1"
    prompt_picker/prompt_picker.sh:442:Copy-edit the selected targets for technical and scientific writing. Change only the wording and punctuation of prose, and make the selected targets consistent. Follow RULES_FILE at all times.
    prompt_picker/prompt_picker.sh:449:- Keep every formatting rule in RULES_FILE, including `$$` placement, `\mkern3mu`, the `` $`...`$ `` inline form, `\qquad (n)` numbering, and "Eq. (n)" references.
    prompt_picker/prompt_picker.sh:453:1. Before editing, make an exact `.bak` copy beside each selected complete target file. If section ranges are selected, also make one exact backup of their source file, `Theory_Guide.md`, as `Theory_Guide.md.bak`.
    prompt_picker/prompt_picker.sh:454:2. Read RULES_FILE completely. Read each selected complete file target fully, if any; for selected Theory Guide sections, inspect only the selected section range(s) listed below. List every symbol, term, and abbreviation within the inspected targets, and note where each is defined.
    prompt_picker/prompt_picker.sh:456:4. Edit selected targets directly. Do not print the file or the changes in the chat.
    prompt_picker/prompt_picker.sh:471:- An "Eq. (n)" reference whose number does not match the intended equation, or that points to a missing equation.
    prompt_picker/prompt_picker.sh:483:    if [[ -n "$target_file" ]]; then
    prompt_picker/prompt_picker.sh:484:        printf '%sTARGET_FILE(s): listed in the selected target files below%s' \
    prompt_picker/prompt_picker.sh:493:    printf '%s' 'Please review and fix all C++ compiler errors, syntax issues, and clangd warnings for the selected targets.'
    prompt_picker/prompt_picker.sh:497:    printf '%s' 'Please inspect the implementation, mathematical logic, and CFD/numerical algorithm (loops, signs, and boundary conditions) to fix bugs in the selected targets.'
    prompt_picker/prompt_picker.sh:501:    printf '%s' 'Please refactor the selected targets without altering their external behavior, applying modern C++ best practices and improving readability.'
    prompt_picker/prompt_picker.sh:505:    printf '%s' 'Please rewrite and redesign the selected targets from scratch with a clean, modern, and high-performance C++ design.'
    prompt_picker/prompt_picker.sh:659:    local target_reference_block
    prompt_picker/prompt_picker.sh:661:    target_reference_block=""
    prompt_picker/prompt_picker.sh:662:    [[ "${3:-1}" == 1 ]] && target_reference_block=$(make_selected_target_reference_block)
    prompt_picker/prompt_picker.sh:663:    if [[ -n "$target_reference_block" ]]; then
    prompt_picker/prompt_picker.sh:664:        prompt+=$'\n\n'"$target_reference_block"
    prompt_picker/prompt_picker.sh:710:        # Let Cinnamon settle before restoring the target window.
    prompt_picker/prompt_picker.sh:859:    local block='Selected Theory Guide section targets (ranges in `Theory_Guide.md`):'
    prompt_picker/prompt_picker.sh:870:                block+=$'\n  Source file: `'"$source_file"'`'
    prompt_picker/prompt_picker.sh:878:    block+=$'\n\nSection instructions:\n- Treat `Theory_Guide_Sections.md` as an index only. Use each exact heading and anchor above to locate its section in `Theory_Guide.md`; do not read the entire guide just to locate it.\n- Inspect only the selected heading and its contents, ending immediately before the next heading of the same or higher level.\n- Apply the selected prompt only within the selected section range(s); do not modify unselected sections or unrelated files.\n- If selected ranges overlap because both a parent and nested section were chosen, preserve the explicit selection boundaries and apply any overlapping change only once.'
    prompt_picker/prompt_picker.sh:882:make_selected_target_reference_block() {
    prompt_picker/prompt_picker.sh:883:    local block="" path target_path source_is_target=0
    prompt_picker/prompt_picker.sh:886:        block='Selected target files (complete files):'
    prompt_picker/prompt_picker.sh:899:        block+=$'\n\nBoth groups above are intended task targets. When the task requires them to be considered together, inspect their relevant contents and keep the changes consistent; do not treat either group as context only.'
    prompt_picker/prompt_picker.sh:908:            while IFS= read -r target_path; do
    prompt_picker/prompt_picker.sh:909:                [[ "$path" == "$target_path" ]] && source_is_target=1
    prompt_picker/prompt_picker.sh:912:        if ((source_is_target)); then
    prompt_picker/prompt_picker.sh:913:            block+=$'\nUse these source files as context for the task. Any file also listed as a target file above remains an edit target; the other source files are context only.'
    prompt_picker/prompt_picker.sh:915:            block+=$'\nUse these as source/context files only; the selected target files and section ranges above define the task targets.'
    prompt_picker/prompt_picker.sh:922:make_target_selection_summary() {
    prompt_picker/prompt_picker.sh:936:selected_theory_guide_file_is_targeted() {
    prompt_picker/prompt_picker.sh:952:        rofi -dmenu -i -no-custom -multi-select -group "Theory Guide sections" -p "Select section(s) or Done:" -matching normal) || return 1
    prompt_picker/prompt_picker.sh:954:    # the accumulated selection unchanged and let the source chooser continue.
    prompt_picker/prompt_picker.sh:973:select_prompt_target_files() {
    prompt_picker/prompt_picker.sh:974:    local selection_role="${1:-target}"
    prompt_picker/prompt_picker.sh:976:    local selected_line selected_type selected_label target_path
    prompt_picker/prompt_picker.sh:977:    local targets="" raw_selection group_label selected_file_paths=""
    prompt_picker/prompt_picker.sh:978:    local selection_prompt="Select ${selection_label} file or Done:"
    prompt_picker/prompt_picker.sh:979:    local manual_prompt="Enter ${selection_label} file path or choose Done:"
    prompt_picker/prompt_picker.sh:982:    if [[ "$selection_role" == "target" ]]; then
    prompt_picker/prompt_picker.sh:990:    if [[ "$selection_role" == "target" && ( -n "$THEORY_GUIDE_INDEX" || "${SYNC_SELECTION:-0}" == 1 ) ]]; then
    prompt_picker/prompt_picker.sh:993:        # explicit Done item is the only way to finish the session.
    prompt_picker/prompt_picker.sh:996:            local target_kind source_options
    prompt_picker/prompt_picker.sh:997:            source_options="FILEPATH.md files"
    prompt_picker/prompt_picker.sh:1000:                source_options+=$'\nDone'
    prompt_picker/prompt_picker.sh:1002:            target_kind=$(printf '%s\n' "$source_options" |
    prompt_picker/prompt_picker.sh:1003:                rofi -dmenu -i -no-custom -p "${SYNC_SELECTION_HEADER:-Select target type:}" -matching normal) || return 1
    prompt_picker/prompt_picker.sh:1004:            case "$target_kind" in
    prompt_picker/prompt_picker.sh:1013:                "FILEPATH.md files")
    prompt_picker/prompt_picker.sh:1019:                        parse_menu_line "$selected_line" selected_type selected_label target_path
    prompt_picker/prompt_picker.sh:1021:                            *$'\n'"$target_path"$'\n'*) ;;
    prompt_picker/prompt_picker.sh:1023:                                selected_file_paths+="${selected_file_paths:+$'\n'}$target_path"
    prompt_picker/prompt_picker.sh:1024:                                SELECTED_TARGET_FILES+="${SELECTED_TARGET_FILES:+ And }$target_path"
    prompt_picker/prompt_picker.sh:1029:                Done) break ;;
    prompt_picker/prompt_picker.sh:1046:            parse_menu_line "$selected_line" selected_type selected_label target_path
    prompt_picker/prompt_picker.sh:1047:            if [[ -n "$targets" ]]; then targets+=" And $target_path"; else targets="$target_path"; fi
    prompt_picker/prompt_picker.sh:1048:            selected_file_paths+="${selected_file_paths:+$'\n'}$target_path"
    prompt_picker/prompt_picker.sh:1052:            target_path=$(printf '%s\n' "Done" |
    prompt_picker/prompt_picker.sh:1054:            target_path=$(trim_input "$target_path")
    prompt_picker/prompt_picker.sh:1055:            [[ "$target_path" == "Done" ]] && break
    prompt_picker/prompt_picker.sh:1056:            [[ -n "$target_path" ]] || return 1
    prompt_picker/prompt_picker.sh:1058:            if [[ -n "$targets" ]]; then targets+=" And $target_path"; else targets="$target_path"; fi
    prompt_picker/prompt_picker.sh:1059:            selected_file_paths+="${selected_file_paths:+$'\n'}$target_path"
    prompt_picker/prompt_picker.sh:1063:    [[ -n "$targets" ]] || return 1
    prompt_picker/prompt_picker.sh:1064:    SELECTED_TARGET_FILES="$targets"
    prompt_picker/prompt_picker.sh:1065:    if [[ "$selection_role" == "target" ]]; then
    prompt_picker/prompt_picker.sh:1071:        printf '%s' "$targets"
    prompt_picker/prompt_picker.sh:1076:    local SYNC_SELECTION=1 SYNC_SELECTION_HEADER="$1" SYNC_ENTITY_LABEL="${2:-target}"
    prompt_picker/prompt_picker.sh:1088:    select_prompt_target_files "target" "$SYNC_ENTITY_LABEL" || return 1
    prompt_picker/prompt_picker.sh:1107:                printf '\n- Heading: `%s`\n  Level: `%s`\n  Source file: `%s`\n' \
    prompt_picker/prompt_picker.sh:1118:# TSV columns: id, base64 category, base64 name, targets, target source, references,
    prompt_picker/prompt_picker.sh:1119:# reference source, base64 body. Disabled sources use a dash.
    prompt_picker/prompt_picker.sh:1137:        "$FILEPATH_PROMPTS_ACTION" "$STATE_PROMPTS_ACTION" "$AGENT_REPORT_PROMPTS_ACTION" \
    prompt_picker/prompt_picker.sh:1150:    local id category64 name64 targets target_source references reference_source body64 extra category name
    prompt_picker/prompt_picker.sh:1154:    while IFS=$'\t' read -r id category64 name64 targets target_source references reference_source body64 extra; do
    prompt_picker/prompt_picker.sh:1156:            body64="$reference_source"; reference_source="$references"; references="$target_source"
    prompt_picker/prompt_picker.sh:1157:            target_source="$targets"; targets="$name64"; name64="$category64"; category64="SW1wb3J0ZWQ="
    prompt_picker/prompt_picker.sh:1163:        CUSTOM_RECORDS+=("$id"$'\t'"$category64"$'\t'"$name64"$'\t'"$targets"$'\t'"$target_source"$'\t'"$references"$'\t'"$reference_source"$'\t'"$body64")
    prompt_picker/prompt_picker.sh:1206:        filepath.create_update) PROMPT_DEF_CATEGORY="$FILEPATH_PROMPTS_ACTION"; PROMPT_DEF_NAME="$LIST_ACTION"; PROMPT_DEF_BODY=$(make_list_prompt) ;;
    prompt_picker/prompt_picker.sh:1219:        cpp.class_pipeline) PROMPT_DEF_CATEGORY="$CPP_PROMPTS_ACTION"; PROMPT_DEF_NAME="$CLASS_PIPELINE_ACTION"; PROMPT_DEF_TARGETS=Yes; PROMPT_DEF_TARGET_SOURCE=Both; PROMPT_DEF_BODY='Analyze the selected C++ class through a staged performance and design review. Apply the edited prompt body to the selected targets.' ;;
    prompt_picker/prompt_picker.sh:1220:        cpp.function_pipeline) PROMPT_DEF_CATEGORY="$CPP_PROMPTS_ACTION"; PROMPT_DEF_NAME="$FUNCTION_PIPELINE_ACTION"; PROMPT_DEF_TARGETS=Yes; PROMPT_DEF_TARGET_SOURCE=Both; PROMPT_DEF_BODY='Analyze the selected C++ function through a staged performance and design review. Apply the edited prompt body to the selected targets.' ;;
    prompt_picker/prompt_picker.sh:1222:        cfd.project_pipeline) PROMPT_DEF_CATEGORY="$CFD_PROMPTS_ACTION"; PROMPT_DEF_NAME="$PROJECT_PIPELINE_ACTION"; PROMPT_DEF_TARGETS=Yes; PROMPT_DEF_TARGET_SOURCE=Both; PROMPT_DEF_BODY='Review the selected CFD project through a staged performance and numerical implementation process. Apply the edited prompt body to the selected targets.' ;;
    prompt_picker/prompt_picker.sh:1230:2. Compare the relevant information in the references with the selected Target Entities.
    prompt_picker/prompt_picker.sh:1231:3. Update the targets based on the references. Modify only the selected Target Entities to bring them into alignment with the references.
    prompt_picker/prompt_picker.sh:1232:4. Never edit, rewrite, reformat, or otherwise modify any reference entity.
    prompt_picker/prompt_picker.sh:1233:5. If a target overlaps any reference entity, do not modify the overlapping reference content; ask for clarification if the requested synchronization requires changing it.
    prompt_picker/prompt_picker.sh:1234:6. For target files, edit the selected files directly.
    prompt_picker/prompt_picker.sh:1235:7. For target sections, edit only the selected section ranges in `Theory_Guide.md`; do not modify unrelated sections.
    prompt_picker/prompt_picker.sh:1236:8. Treat `Theory_Guide_Sections.md` as an index only. Locate each selected section in `Theory_Guide.md` by its exact heading and anchor, and inspect or edit only that heading's range, ending immediately before the next heading of the same or higher level.
    prompt_picker/prompt_picker.sh:1237:9. If multiple targets or references are selected, preserve their associations and avoid applying unrelated reference information to a target.
    prompt_picker/prompt_picker.sh:1246:            PROMPT_DEF_BODY='Create a backup of each selected complete file in the same directory, using its original filename with `.bak` appended. Each backup must be an exact, byte-for-byte copy; overwrite an existing backup. Do not edit or otherwise change any target. For selected Theory Guide section ranges, also create one exact backup of the whole source file `Theory_Guide.md` as `Theory_Guide.md.bak`, unless that complete file is already selected and backed up.' ;;
    prompt_picker/prompt_picker.sh:1250:            PROMPT_DEF_BODY='Restore each selected complete file from its neighboring `.bak` file as an exact copy, replacing the target and keeping the backup unchanged. For selected Theory Guide section ranges whose source file is not also selected as a complete target, restore only those ranges from `Theory_Guide.md.bak`; preserve every unselected section and do not modify another file. If selected ranges overlap, restore the overlapping content only once.' ;;
    prompt_picker/prompt_picker.sh:1263:    local id category64 name64 targets target_source references reference_source body64 extra
    prompt_picker/prompt_picker.sh:1267:    while IFS=$'\t' read -r id category64 name64 targets target_source references reference_source body64 extra; do
    prompt_picker/prompt_picker.sh:1273:        BUILTIN_OVERRIDE_RECORDS+=("$id"$'\t'"$category64"$'\t'"$name64"$'\t'"$targets"$'\t'"$target_source"$'\t'"$references"$'\t'"$reference_source"$'\t'"$body64")
    prompt_picker/prompt_picker.sh:1455:            '2. FILEPATH.md:3. FILEPATH.md') PROMPT_DEF_CATEGORY="$FILEPATH_PROMPTS_ACTION" ;;
    prompt_picker/prompt_picker.sh:1487:    local row="$1" kind="$2" id="$3" category="$4" name="$5" targets="$6" target_source="$7"
    prompt_picker/prompt_picker.sh:1488:    local references="$8" reference_source="$9" body="${10}" overridden="${11}"
    prompt_picker/prompt_picker.sh:1489:    local default_category="${12}" default_name="${13}" default_targets="${14}"
    prompt_picker/prompt_picker.sh:1490:    local default_target_source="${15}" default_references="${16}" default_reference_source="${17}"
    prompt_picker/prompt_picker.sh:1497:        "$targets" "$target_source" "$references" "$reference_source" \
    prompt_picker/prompt_picker.sh:1500:        "$default_targets" "$default_target_source" "$default_references" "$default_reference_source" \
    prompt_picker/prompt_picker.sh:1505:    local kind="$1" id="$2" category64="$3" name64="$4" targets="$5" target_source="$6"
    prompt_picker/prompt_picker.sh:1506:    local references="$7" reference_source="$8" body64="$9" disposition="${10}"
    prompt_picker/prompt_picker.sh:1515:    case "$targets:$target_source" in Yes:FILEPATH.md|Yes:Theory_Guide_Sections.md|Yes:Both|No:-) ;; *) report_prompt_error "Invalid target settings."; return 1 ;; esac
    prompt_picker/prompt_picker.sh:1516:    case "$references:$reference_source" in Yes:FILEPATH.md|Yes:Theory_Guide_Sections.md|Yes:Both|No:-) ;; *) report_prompt_error "Invalid reference settings."; return 1 ;; esac
    prompt_picker/prompt_picker.sh:1542:        record="$id"$'\t'"$category64"$'\t'"$name64"$'\t'"$targets"$'\t'"$target_source"$'\t'"$references"$'\t'"$reference_source"$'\t'"$body64"
    prompt_picker/prompt_picker.sh:1583:            record="$id"$'\t'"$category64"$'\t'"$name64"$'\t'"$targets"$'\t'"$target_source"$'\t'"$references"$'\t'"$reference_source"$'\t'"$body64"
    prompt_picker/prompt_picker.sh:1616:    local -a standard_categories=("$GIT_PROMPTS_ACTION" "$AGENTS_PROMPTS_ACTION" "$FILEPATH_PROMPTS_ACTION" \
    prompt_picker/prompt_picker.sh:1672:    local name body category placement existing category_label has_targets=No has_references=No target_source=- reference_source=-
    prompt_picker/prompt_picker.sh:1711:    has_targets=$(printf '%s\n' Yes No | rofi -dmenu -i -no-custom -p "Has Targets?:" -matching normal) || return 0
    prompt_picker/prompt_picker.sh:1712:    case "$has_targets" in Yes|No) ;; *) return 0 ;; esac
    prompt_picker/prompt_picker.sh:1713:    if [[ "$has_targets" == Yes ]]; then
    prompt_picker/prompt_picker.sh:1714:        target_source=$(printf '%s\n' FILEPATH.md Theory_Guide_Sections.md Both | rofi -dmenu -i -no-custom -p "Target Source:" -matching normal) || return 0
    prompt_picker/prompt_picker.sh:1715:        case "$target_source" in FILEPATH.md|Theory_Guide_Sections.md|Both) ;; *) return 0 ;; esac
    prompt_picker/prompt_picker.sh:1717:    has_references=$(printf '%s\n' Yes No | rofi -dmenu -i -no-custom -p "Has References?:" -matching normal) || return 0
    prompt_picker/prompt_picker.sh:1718:    case "$has_references" in Yes|No) ;; *) return 0 ;; esac
    prompt_picker/prompt_picker.sh:1719:    if [[ "$has_references" == Yes ]]; then
    prompt_picker/prompt_picker.sh:1720:        reference_source=$(printf '%s\n' FILEPATH.md Theory_Guide_Sections.md Both | rofi -dmenu -i -no-custom -p "Reference Source:" -matching normal) || return 0
    prompt_picker/prompt_picker.sh:1721:        case "$reference_source" in FILEPATH.md|Theory_Guide_Sections.md|Both) ;; *) return 0 ;; esac
    prompt_picker/prompt_picker.sh:1734:        printf '%s\t%s\t%s\t%s\t%s\t%s\t%s\t%s\n' "$identifier" "$encoded_category" "$encoded_name" "$has_targets" "$target_source" "$has_references" "$reference_source" "$encoded_body" >> "$temporary" &&
    prompt_picker/prompt_picker.sh:1752:        [[ "$configured" == FILEPATH.md || "$configured" == Both ]] && [[ -n "$FILE_PATH" ]] && options="FILEPATH.md files"
    prompt_picker/prompt_picker.sh:1753:        if [[ ( "$configured" == Theory_Guide_Sections.md || "$configured" == Both ) && -n "$THEORY_GUIDE_INDEX" ]]; then
    prompt_picker/prompt_picker.sh:1760:        [[ -n "$files$SELECTED_THEORY_SECTION_LINES" ]] && options+=$'\nDone'
    prompt_picker/prompt_picker.sh:1763:            "FILEPATH.md files")
    prompt_picker/prompt_picker.sh:1764:                [[ "$configured" == FILEPATH.md || "$configured" == Both ]] && [[ -n "$FILE_PATH" ]] || return 1
    prompt_picker/prompt_picker.sh:1765:                raw=$(printf '%s\n' "$FILE_MENU_LIST" | rofi -dmenu -i -no-custom -multi-select -group "$role" -p "Select $role file or Done:" -matching normal) || return 1
    prompt_picker/prompt_picker.sh:1774:                [[ "$configured" == Theory_Guide_Sections.md || "$configured" == Both ]] && [[ -n "$THEORY_GUIDE_INDEX" ]] || return 1
    prompt_picker/prompt_picker.sh:1777:            Done) [[ -n "$files$SELECTED_THEORY_SECTION_LINES" ]] || continue; break ;;
    prompt_picker/prompt_picker.sh:1786:    local category="$1" name="$2" targets="$3" target_source="$4"
    prompt_picker/prompt_picker.sh:1787:    local references="$5" reference_source="$6" body="$7" block=""
    prompt_picker/prompt_picker.sh:1788:    local target_files="" target_sections="" reference_files="" reference_sections=""
    prompt_picker/prompt_picker.sh:1789:    if [[ "$targets" == Yes ]]; then
    prompt_picker/prompt_picker.sh:1790:        select_custom_entities targets "$target_source" || return 0
    prompt_picker/prompt_picker.sh:1791:        target_files="$CUSTOM_SELECTED_FILES"; target_sections="$CUSTOM_SELECTED_SECTIONS"
    prompt_picker/prompt_picker.sh:1792:        block=$(make_sync_entities_block "Editable targets (process according to the prompt body):" "$target_files" "$target_sections")
    prompt_picker/prompt_picker.sh:1794:    if [[ "$references" == Yes ]]; then
    prompt_picker/prompt_picker.sh:1795:        select_custom_entities references "$reference_source" || return 0
    prompt_picker/prompt_picker.sh:1796:        reference_files="$CUSTOM_SELECTED_FILES"; reference_sections="$CUSTOM_SELECTED_SECTIONS"
    prompt_picker/prompt_picker.sh:1798:        block+="$(make_sync_entities_block "Read-only references (do not modify):" "$reference_files" "$reference_sections")"
    prompt_picker/prompt_picker.sh:1800:    if [[ -n "$target_sections$reference_sections" ]]; then
    prompt_picker/prompt_picker.sh:1801:        block+=$'\n\nTreat `Theory_Guide_Sections.md` as an index only. Locate each selected heading and anchor in `Theory_Guide.md`; restrict inspection or editing to its section range, ending before the next heading of the same or higher level. When parent and nested sections overlap, respect the explicit boundaries and process the overlap only once.'
    prompt_picker/prompt_picker.sh:1809:    local selected_id="$1" id category64 name64 targets target_source references reference_source body64 body index selected=-1
    prompt_picker/prompt_picker.sh:1816:    IFS=$'\t' read -r id category64 name64 targets target_source references reference_source body64 <<< "${CUSTOM_RECORDS[selected]}"
    prompt_picker/prompt_picker.sh:1820:        "$targets" "$target_source" "$references" "$reference_source" "$body"
    prompt_picker/prompt_picker.sh:1840:    local action_rows="" edit_records="" category64 name64 targets target_source references reference_source body64 disposition
    prompt_picker/prompt_picker.sh:1899:                local custom_index custom_record custom_id custom_category64 custom_name64 custom_targets custom_target_source custom_references custom_reference_source custom_body64 custom_body
    prompt_picker/prompt_picker.sh:1902:                IFS=$'\t' read -r custom_id custom_category64 custom_name64 custom_targets custom_target_source custom_references custom_reference_source custom_body64 <<< "${CUSTOM_RECORDS[custom_index]}"
    prompt_picker/prompt_picker.sh:1906:                    "${CUSTOM_CATEGORIES[custom_index]}" "${CUSTOM_NAMES[custom_index]}" "$custom_targets" "$custom_target_source" \
    prompt_picker/prompt_picker.sh:1907:                    "$custom_references" "$custom_reference_source" "$custom_body" No \
    prompt_picker/prompt_picker.sh:1908:                    "${CUSTOM_CATEGORIES[custom_index]}" "${CUSTOM_NAMES[custom_index]}" "$custom_targets" "$custom_target_source" \
    prompt_picker/prompt_picker.sh:1909:                    "$custom_references" "$custom_reference_source" "$custom_body")"
    prompt_picker/prompt_picker.sh:1920:            IFS=$'\t' read -r edit_kind edit_id category64 name64 targets target_source references reference_source body64 disposition <<< "$edit_payload"
    prompt_picker/prompt_picker.sh:1928:            if save_prompt_edit "$edit_kind" "$edit_id" "$category64" "$name64" "$targets" "$target_source" \
    prompt_picker/prompt_picker.sh:1929:                "$references" "$reference_source" "$body64" "$disposition"; then
    prompt_picker/prompt_picker.sh:2007:    chosen_action=$(show_prompt_submenu "FILEPATH.md:" "$LIST_ACTION") || return 0
    prompt_picker/prompt_picker.sh:2074:            select_prompt_target_files || return 0
    prompt_picker/prompt_picker.sh:2076:            SELECTION_SUMMARY=$(make_target_selection_summary "target (Group 1 of 1)")
    prompt_picker/prompt_picker.sh:2081:            select_prompt_target_files || return 0
    prompt_picker/prompt_picker.sh:2083:            SELECTION_SUMMARY=$(make_target_selection_summary "target (Group 1 of 1)")
    prompt_picker/prompt_picker.sh:2100:            select_prompt_target_files || return 0
    prompt_picker/prompt_picker.sh:2102:            SELECTION_SUMMARY=$(make_target_selection_summary "target (Group 1 of 1)")
    prompt_picker/prompt_picker.sh:2107:            select_prompt_target_files || return 0
    prompt_picker/prompt_picker.sh:2109:            SELECTION_SUMMARY=$(make_target_selection_summary "target (Group 1 of 1)")
    prompt_picker/prompt_picker.sh:2114:            select_prompt_target_files || return 0
    prompt_picker/prompt_picker.sh:2116:            SELECTION_SUMMARY=$(make_target_selection_summary "target (Group 1 of 1)")
    prompt_picker/prompt_picker.sh:2121:            select_prompt_target_files || return 0
    prompt_picker/prompt_picker.sh:2123:            SELECTION_SUMMARY=$(make_target_selection_summary "target (Group 1 of 1)")
    prompt_picker/prompt_picker.sh:2147:            select_prompt_target_files || return 0
    prompt_picker/prompt_picker.sh:2149:            SELECTION_SUMMARY=$(make_target_selection_summary "target (Group 1 of 1)")
    prompt_picker/prompt_picker.sh:2154:            select_prompt_target_files || return 0
    prompt_picker/prompt_picker.sh:2156:            SELECTION_SUMMARY=$(make_target_selection_summary "target (Group 1 of 1)")
    prompt_picker/prompt_picker.sh:2181:            local target_files target_sections reference_files reference_sections sync_prompt
    prompt_picker/prompt_picker.sh:2183:            select_sync_entities "Select Target Entity/Entities (To Be Updated)" "target" || return 0
    prompt_picker/prompt_picker.sh:2184:            target_files="$SYNC_SELECTED_FILES"; target_sections="$SYNC_SELECTED_SECTIONS"
    prompt_picker/prompt_picker.sh:2186:            select_sync_entities "Select Reference Entity/Entities (Read-Only)" "reference" || return 0
    prompt_picker/prompt_picker.sh:2187:            reference_files="$SYNC_SELECTED_FILES"; reference_sections="$SYNC_SELECTED_SECTIONS"
    prompt_picker/prompt_picker.sh:2188:            [[ -n "$target_files$target_sections" && -n "$reference_files$reference_sections" ]] || return 0
    prompt_picker/prompt_picker.sh:2189:            SELECTION_SUMMARY="Target entities selected; read-only reference entities selected"
    prompt_picker/prompt_picker.sh:2190:            sync_prompt=$(make_sync_entities_block 'Target Entities — To Be Updated' "$target_files" "$target_sections")
    prompt_picker/prompt_picker.sh:2191:            sync_prompt+=$'\n\n'"$(make_sync_entities_block 'Reference Entities — Read-Only' "$reference_files" "$reference_sections")"
    prompt_picker/prompt_picker.sh:2195:2. Compare the relevant information in the references with the selected Target Entities.
    prompt_picker/prompt_picker.sh:2196:3. Update the targets based on the references. Modify only the selected Target Entities to bring them into alignment with the references.
    prompt_picker/prompt_picker.sh:2197:4. Never edit, rewrite, reformat, or otherwise modify any reference entity.
    prompt_picker/prompt_picker.sh:2198:5. If a target overlaps any reference entity, do not modify the overlapping reference content; ask for clarification if the requested synchronization requires changing it.
    prompt_picker/prompt_picker.sh:2199:6. For target files, edit the selected files directly.
    prompt_picker/prompt_picker.sh:2200:7. For target sections, edit only the selected section ranges in `Theory_Guide.md`; do not modify unrelated sections.
    prompt_picker/prompt_picker.sh:2201:8. Treat `Theory_Guide_Sections.md` as an index only. Locate each selected section in `Theory_Guide.md` by its exact heading and anchor, and inspect or edit only that heading's range, ending immediately before the next heading of the same or higher level.
    prompt_picker/prompt_picker.sh:2202:9. If multiple targets or references are selected, preserve their associations and avoid applying unrelated reference information to a target.
    prompt_picker/prompt_picker.sh:2211:            select_prompt_target_files || return 0
    prompt_picker/prompt_picker.sh:2213:            SELECTION_SUMMARY=$(make_target_selection_summary "target (Group 1 of 1)")
    prompt_picker/prompt_picker.sh:2218:            elif [[ -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]] && ! selected_theory_guide_file_is_targeted; then
    prompt_picker/prompt_picker.sh:2224:            select_prompt_target_files || return 0
    prompt_picker/prompt_picker.sh:2226:            SELECTION_SUMMARY=$(make_target_selection_summary "target (Group 1 of 1)")
    prompt_picker/prompt_picker.sh:2231:            elif [[ -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]] && ! selected_theory_guide_file_is_targeted; then
    prompt_picker/prompt_picker.sh:2232:                restore_prompt+=$'\n\nFor selected section ranges whose source file is not also listed as a complete target file, restore only those ranges from `Theory_Guide.md.bak`, preserving all unselected sections. If a source file is already a complete target file, its complete-file restore covers its selected sections; do not restore those ranges a second time.'
    prompt_picker/prompt_picker.sh:2278:        if [[ "$chosen_action" == "$FILEPATH_PROMPTS_ACTION" ]]; then
    prompt_picker/prompt_picker.sh:2416:    local target_paths
    prompt_picker/prompt_picker.sh:2418:    target_paths=$(select_prompt_target_files "remove") || return 0
    prompt_picker/prompt_picker.sh:2419:    SELECTION_SUMMARY="remove (Group 1 of 1): $target_paths"
    prompt_picker/prompt_picker.sh:2420:    if [[ "$target_paths" == *" And "* ]]; then
    prompt_picker/prompt_picker.sh:2421:        REMOVE_MESSAGE="Safely remove the following files using \`git rm\` so Git properly stages the deletions, and verify with \`git status\`: $target_paths."
    prompt_picker/prompt_picker.sh:2423:        REMOVE_MESSAGE="Safely remove '$target_paths' file using \`git rm\` so Git properly stages the deletion, and verify with \`git status\`."
    prompt_picker/prompt_picker.sh:2430:    local selected_line current_desc target_path new_name rename_desc=""
    prompt_picker/prompt_picker.sh:2442:            parse_menu_line "$selected_line" selected_type selected_label target_path
    prompt_picker/prompt_picker.sh:2444:            target_path=$(rofi -dmenu -p "Enter file path to rename:" </dev/null) || exit 0
    prompt_picker/prompt_picker.sh:2445:            target_path=$(trim_input "$target_path")
    prompt_picker/prompt_picker.sh:2446:            [[ -n "$target_path" ]] || exit 0
    prompt_picker/prompt_picker.sh:2447:            current_desc="$target_path"
    prompt_picker/prompt_picker.sh:2450:        new_name=$(rofi -dmenu -p "Enter new name for $target_path:" </dev/null) || exit 0
    prompt_picker/prompt_picker.sh:2460:            printf '%s\n' "1. Add File" "2. Done" |
    prompt_picker/prompt_picker.sh:2466:            "2. Done") break ;;
    prompt_picker/prompt_picker.sh:2476:    local selected_line current_desc target_path new_path move_desc=""
    prompt_picker/prompt_picker.sh:2488:            parse_menu_line "$selected_line" selected_type selected_label target_path
    prompt_picker/prompt_picker.sh:2490:            target_path=$(rofi -dmenu -p "Enter file path to move:" </dev/null) || exit 0
    prompt_picker/prompt_picker.sh:2491:            target_path=$(trim_input "$target_path")
    prompt_picker/prompt_picker.sh:2492:            [[ -n "$target_path" ]] || exit 0
    prompt_picker/prompt_picker.sh:2493:            current_desc="$target_path"
    prompt_picker/prompt_picker.sh:2496:        new_path=$(rofi -dmenu -p "Enter new path for $target_path:" </dev/null) || exit 0
    prompt_picker/prompt_picker.sh:2506:            printf '%s\n' "1. Add File" "2. Done" |
    prompt_picker/prompt_picker.sh:2512:            "2. Done") break ;;
    prompt_picker/prompt_picker.sh:2535:    THEORY_GUIDE_INDEX="$(dirname -- "$FILE_PATH")/Theory_Guide_Sections.md"
    prompt_picker/prompt_picker.sh:2591:                rofi -dmenu -i -no-custom -p "ApexFVM Stage for target:" -matching fuzzy
    prompt_picker/prompt_picker.sh:2606:3. Ensure that data structures are reused across time steps using proper references or pointer swapping (e.g., `std::swap`) to maintain 100% memory locality and avoid memory fragmentation.
    prompt_picker/prompt_picker.sh:2621:2. Refactor these signatures to pass by reference (`const T&` for read-only access, or `T&` when modification is required) or leverage Move Semantics (`std::move`) where resource ownership transfer is intended.
    prompt_picker/prompt_picker.sh:2625:Do not touch CMake flags or Heap allocation loops yet; keep your strict focus entirely on function parameter passing, references, and eliminating redundant copying overhead.
    prompt_picker/prompt_picker.sh:2653:2. Inject high-performance optimization flags for the `Release` profile targeting GCC/Clang (e.g., `-O3`, `-march=native` to leverage local CPU architecture instruction sets like AVX/SSE, and `-flto` for Link-Time Optimization).
    prompt_picker/prompt_picker.sh:2691:                rofi -dmenu -i -no-custom -p "Class Pipeline Stage for target:" -matching fuzzy
    prompt_picker/prompt_picker.sh:2734:2. Audit template structure: verify that templated class definitions and their member implementations are correctly placed in header files (`.h`/`.hpp` or dedicated `-impl.hpp` files) to prevent linker errors (`undefined reference`) and satisfy ODR.
    prompt_picker/prompt_picker.sh:2756:                rofi -dmenu -i -no-custom -p "Function Pipeline Stage for target:" -matching fuzzy
    prompt_picker/prompt_picker.sh:2772:Do not focus on parameter passing by reference, exception handling specs, or header-include hygiene in this step. Focus purely on inlining and compile-time evaluation.
    prompt_picker/prompt_picker.sh:2782:1. Audit parameter types: ensure large data structures, fields, arrays, or custom objects are never passed by-value, enforcing pass-by-reference-to-const (`const T&`) to prevent heavy, redundant memory copying.
    prompt_picker/prompt_picker.sh:2810:    "1. None (Just Paste File Path)"|"3. Done")
    ✓ • 0ms

## Activity

    $ rg --files --hidden -g 'FILEPATH.md' -g 'Theory_Guide_Sections.md' -g '!README*' -g '!AGENTS.md' -g '!**/.git/**'
    FILEPATH.md
    ✓ • 0ms

## Activity

    $ rg -n '^(discover|find|select|parse|make|build|render|show|resolve|load|collect|generate|list)_[a-zA-Z0-9_]*\(\)|^[a-zA-Z0-9_]+\(\)|FILEPATH|THEORY_GUIDE_INDEX' prompt_picker/prompt_picker.sh
    7:TARGET_FILE="FILEPATH.md"
    23:rofi() {
    27:trim_input() {
    38:find_target_in_dir() {
    55:search_pid_tree_for_targets() {
    115:FILEPATH_PROMPTS_ACTION="3. FILEPATH.md"
    140:THEORY_GUIDE_INDEX_ACTION="Theory Guide Sections"
    152:THEORY_GUIDE_INDEX=""
    159:make_delete_branch_message() {
    177:make_agents_prompt() {
    183:make_list_prompt() {
    185:Inspect workspace and update `FILEPATH.md` at project root using its embedded schema.
    192:make_agent_report_prompt() {
    213:make_task_plan_prompt() {
    252:make_create_state_prompt() {
    264:make_theory_guide_sections_prompt() {
    285:make_update_theory_guide_sections_prompt() {
    313:make_exec_task_prompt() {
    345:make_state_update_prompt() {
    363:make_backup_file_prompt() {
    385:make_restore_file_prompt() {
    407:make_fix_markdown_prompt() {
    437:make_scientific_copy_editor_prompt() {
    492:make_fix_compiler_prompt() {
    496:make_fix_logic_prompt() {
    500:make_refactor_prompt() {
    504:make_rewrite_prompt() {
    508:make_commit_changes_prompt() {
    522:make_commit_prompt() {
    543:make_push_commits_prompt() {
    554:make_create_branch_prompt() {
    561:show_create_branch_prompt() {
    571:make_switch_branch_prompt() {
    578:show_switch_branch_prompt() {
    588:make_delete_named_branch_prompt() {
    595:show_delete_named_branch_prompt() {
    605:run_git_prompt_operation() {
    621:show_git_prompts_menu() {
    647:report_prompt_error() {
    655:copy_and_paste_prompt() {
    775:load_theory_guide_sections() {
    856:make_theory_sections_block() {
    882:make_selected_target_reference_block() {
    922:make_target_selection_summary() {
    936:selected_theory_guide_file_is_targeted() {
    945:select_theory_guide_sections() {
    947:    load_theory_guide_sections "$THEORY_GUIDE_INDEX" || {
    948:        report_prompt_error "Could not load sections from $THEORY_GUIDE_INDEX. Fix the malformed index rows and try again."
    967:show_delete_branch_message() {
    973:select_prompt_target_files() {
    990:    if [[ "$selection_role" == "target" && ( -n "$THEORY_GUIDE_INDEX" || "${SYNC_SELECTION:-0}" == 1 ) ]]; then
    997:            source_options="FILEPATH.md files"
    998:            [[ -n "$THEORY_GUIDE_INDEX" ]] && source_options+=$'\n'"$THEORY_GUIDE_INDEX_ACTION"
    1005:                "$THEORY_GUIDE_INDEX_ACTION")
    1013:                "FILEPATH.md files")
    1075:select_sync_entities() {
    1093:make_sync_entities_block() {
    1120:custom_prompt_storage() {
    1134:custom_prompt_category_label() {
    1137:        "$FILEPATH_PROMPTS_ACTION" "$STATE_PROMPTS_ACTION" "$AGENT_REPORT_PROMPTS_ACTION" \
    1149:load_custom_prompts() {
    1167:decode_prompt_body() {
    1172:builtin_prompt_ids() {
    1185:builtin_prompt_definition() {
    1206:        filepath.create_update) PROMPT_DEF_CATEGORY="$FILEPATH_PROMPTS_ACTION"; PROMPT_DEF_NAME="$LIST_ACTION"; PROMPT_DEF_BODY=$(make_list_prompt) ;;
    1262:load_builtin_prompt_overrides() {
    1278:load_builtin_prompt_hidden() {
    1299:builtin_prompt_is_hidden() {
    1307:delete_prompt_record() {
    1390:restore_builtin_prompt() {
    1442:apply_builtin_prompt_override() {
    1455:            '2. FILEPATH.md:3. FILEPATH.md') PROMPT_DEF_CATEGORY="$FILEPATH_PROMPTS_ACTION" ;;
    1474:builtin_prompt_id_for_action() {
    1486:encode_prompt_edit_record() {
    1504:save_prompt_edit() {
    1515:    case "$targets:$target_source" in Yes:FILEPATH.md|Yes:Theory_Guide_Sections.md|Yes:Both|No:-) ;; *) report_prompt_error "Invalid target settings."; return 1 ;; esac
    1516:    case "$references:$reference_source" in Yes:FILEPATH.md|Yes:Theory_Guide_Sections.md|Yes:Both|No:-) ;; *) report_prompt_error "Invalid reference settings."; return 1 ;; esac
    1611:list_prompt_categories() {
    1616:    local -a standard_categories=("$GIT_PROMPTS_ACTION" "$AGENTS_PROMPTS_ACTION" "$FILEPATH_PROMPTS_ACTION" \
    1651:restore_hidden_prompt_menu() {
    1671:add_custom_prompt() {
    1714:        target_source=$(printf '%s\n' FILEPATH.md Theory_Guide_Sections.md Both | rofi -dmenu -i -no-custom -p "Target Source:" -matching normal) || return 0
    1715:        case "$target_source" in FILEPATH.md|Theory_Guide_Sections.md|Both) ;; *) return 0 ;; esac
    1720:        reference_source=$(printf '%s\n' FILEPATH.md Theory_Guide_Sections.md Both | rofi -dmenu -i -no-custom -p "Reference Source:" -matching normal) || return 0
    1721:        case "$reference_source" in FILEPATH.md|Theory_Guide_Sections.md|Both) ;; *) return 0 ;; esac
    1746:select_custom_entities() {
    1752:        [[ "$configured" == FILEPATH.md || "$configured" == Both ]] && [[ -n "$FILE_PATH" ]] && options="FILEPATH.md files"
    1753:        if [[ ( "$configured" == Theory_Guide_Sections.md || "$configured" == Both ) && -n "$THEORY_GUIDE_INDEX" ]]; then
    1754:            options+="${options:+$'\n'}$THEORY_GUIDE_INDEX_ACTION"
    1763:            "FILEPATH.md files")
    1764:                [[ "$configured" == FILEPATH.md || "$configured" == Both ]] && [[ -n "$FILE_PATH" ]] || return 1
    1773:            "$THEORY_GUIDE_INDEX_ACTION")
    1774:                [[ "$configured" == Theory_Guide_Sections.md || "$configured" == Both ]] && [[ -n "$THEORY_GUIDE_INDEX" ]] || return 1
    1785:run_prompt_with_settings() {
    1808:run_saved_prompt() {
    1823:run_builtin_prompt_override() {
    1838:show_prompt_submenu() {
    1967:handle_prompt_submenu_selection() {
    1992:show_agents_prompts_menu() {
    2004:show_filepath_prompts_menu() {
    2007:    chosen_action=$(show_prompt_submenu "FILEPATH.md:" "$LIST_ACTION") || return 0
    2015:show_state_prompts_menu() {
    2028:show_agent_report_prompts_menu() {
    2039:show_task_plan_prompts_menu() {
    2052:show_theory_guide_sections_menu() {
    2065:show_markdown_prompts_menu() {
    2091:show_cpp_prompts_menu() {
    2138:show_cfd_prompts_menu() {
    2171:show_file_operations_menu() {
    2240:show_main_project_prompts_menu() {
    2278:        if [[ "$chosen_action" == "$FILEPATH_PROMPTS_ACTION" ]]; then
    2347:make_raw_desc() {
    2361:get_file_menu_list() {
    2383:trim() {
    2389:parse_menu_line() {
    2402:describe_menu_line() {
    2415:show_remove_prompt() {
    2429:show_rename_prompt() {
    2475:show_move_prompt() {
    2535:    THEORY_GUIDE_INDEX="$(dirname -- "$FILE_PATH")/Theory_Guide_Sections.md"
    2536:    [[ -f "$THEORY_GUIDE_INDEX" && -f "$(dirname -- "$FILE_PATH")/Theory_Guide.md" ]] || THEORY_GUIDE_INDEX=""
    2546:select_root_files() {
    ✓ • 0ms

## Activity

    $ rg -n '^def |class .*Picker|FILEPATH|Theory_Guide_Sections|select|Done' prompt_picker/picker_ui.py
    14:def menu_client(arguments):
    52:def menu_reply_value(request, value):
    59:def matches_filter(item, text, fuzzy=False):
    70:def wrapped_index(index, count, direction):
    80:    """A stable selection of original menu rows, independent of filtering."""
    81:    def __init__(self, items, selected=None, minimum=1, maximum=None):
    83:        selected = list(selected or [])
    84:        self.selected = set(selected)
    85:        self.last_selected = selected[-1] if selected else None
    90:        if index in self.selected:
    91:            self.selected.remove(index)
    92:            if index == self.last_selected:
    93:                self.last_selected = max(self.selected) if self.selected else None
    95:            self.selected.add(index)
    96:            self.last_selected = index
    103:        return [item for index, item in enumerate(self.items) if index in self.selected]
    109:        return 'No files selected' if not self.selected else ''
    112:        marker = '✓  ' if index in self.selected else '□  '
    116:        count = len(self.selected)
    124:def multi_key_action(key, list_focused, done_focused):
    125:    """Return the multi-select action for a key and its current focus target."""
    135:def multi_right_moves_to_done(highlighted_item, last_selected):
    136:    """Whether Right is on the row for the most recently selected file."""
    137:    return highlighted_item is not None and highlighted_item == last_selected
    140:def preferred_multi_index(selected):
    141:    """Choose a selected row as the initial highlight when restoring a group."""
    142:    return selected[-1] if selected else None
    145:def menu_row_value(items, row_index, by_index=False, multi=False):
    154:def decode_prompt_edit_record(record):
    180:def prompt_delete_confirmation(record):
    188:def delete_prompt_action_payload(record, response, affirmative_response):
    197:def run_window(script):
    203:    class PickerWindow(Gtk.Window):
    235:            self.selection_label = Gtk.Label(xalign=0)
    236:            self.selection_label.set_line_wrap(True)
    237:            box.pack_start(self.selection_label, False, False, 0)
    274:            self.selection_panel = Gtk.Frame(label='Selected files')
    275:            self.selection_panel.set_size_request(200, -1)
    276:            self.selection_list = Gtk.ListBox()
    277:            self.selection_list.set_selection_mode(Gtk.SelectionMode.NONE)
    278:            self.selection_list.set_can_focus(False)
    279:            selection_scroller = Gtk.ScrolledWindow()
    280:            selection_scroller.set_policy(Gtk.PolicyType.NEVER, Gtk.PolicyType.AUTOMATIC)
    281:            selection_scroller.add(self.selection_list)
    282:            self.selection_empty = Gtk.Label(label='No files selected', xalign=0)
    283:            self.selection_empty.set_line_wrap(True)
    284:            selection_content = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=6)
    287:            selection_content.pack_start(self.done_action, False, False, 0)
    288:            selection_content.pack_start(self.selection_empty, False, False, 6)
    289:            selection_content.pack_start(selection_scroller, True, True, 0)
    290:            self.selection_panel.add(selection_content)
    291:            self.selection_empty.hide()
    294:            self.main_pane.pack2(self.selection_panel, False, False)
    318:            self.selection_panel.hide()
    448:            self.multi = '-multi-select' in args
    499:                self.selection_label.set_text('Selections: ' + self.final_summary)
    501:            prior_selection = prior_value if isinstance(prior_value, list) else []
    502:            self.multi_selection = MultiSelection(request['items'], prior_selection) if self.multi else None
    504:                self.selection_panel.show_all()
    506:                self.selection_panel.hide()
    514:            self.update_selection_summary()
    532:                model, row = self.view.get_selection().get_selected()
    543:                display = (self.multi_selection.display(index)
    558:            selection = self.view.get_selection()
    560:                selection.select_iter(match_row)
    562:                selection.select_path(Gtk.TreePath.new_from_indices([0]))
    568:        def selected_value(self):
    569:            model, row = self.view.get_selection().get_selected()
    579:            model, row = self.view.get_selection().get_selected()
    586:            self.multi_selection.toggle(index)
    588:            self.update_selection_summary()
    715:            source_options = ('FILEPATH.md', 'Theory_Guide_Sections.md', 'Both')
    764:            reset_selected = False
    780:                    reset_selected = True
    797:                reset_to_default = (reset_selected and
    822:        def update_selection_summary(self):
    824:                self.selection_label.set_text(('Selections: ' + self.final_summary)
    829:            values = self.multi_selection.values()
    831:            error = self.multi_selection.validation_error()
    832:            self.selection_label.set_text(
    835:            self.update_selection_panel()
    836:            self.done_button.set_label('Done')
    837:            # Keep Done focusable even when the count is invalid so Enter can
    841:        def update_selection_panel(self):
    842:            for child in self.selection_list.get_children():
    843:                self.selection_list.remove(child)
    844:            values = self.multi_selection.panel_items()
    845:            self.selection_empty.set_visible(not values)
    852:                self.selection_list.add(row)
    859:                error = self.multi_selection.validation_error()
    861:                    self.selection_label.set_text(self.selection_label.get_text() + ' — ' + error)
    863:                value = self.multi_selection.values()
    865:                                    sorted(self.multi_selection.selected))
    869:            value = self.selected_value()
    877:            """Commit a non-file action row in a mixed multi-select menu."""
    880:            value = self.selected_value()
    931:                    model, row = self.view.get_selection().get_selected()
    935:                            highlighted_item, self.multi_selection.last_selected):
    951:                    model, row = self.view.get_selection().get_selected()
    972:                model, row = self.view.get_selection().get_selected()
    978:                    self.view.get_selection().select_path(path)
    ✓ • 0ms

## Activity

    $ sed -n '965,1120p' prompt_picker/prompt_picker.sh; sed -n '1738,1810p' prompt_picker/prompt_picker.sh
    }
    
    show_delete_branch_message() {
        local message
        message=$(make_delete_branch_message)
        copy_and_paste_prompt "$message"
    }
    
    select_prompt_target_files() {
        local selection_role="${1:-target}"
        local selection_label="${2:-$selection_role}"
        local selected_line selected_type selected_label target_path
        local targets="" raw_selection group_label selected_file_paths=""
        local selection_prompt="Select ${selection_label} file or Done:"
        local manual_prompt="Enter ${selection_label} file path or choose Done:"
    
        SELECTED_TARGET_FILES=""
        if [[ "$selection_role" == "target" ]]; then
            SELECTED_TARGET_FILE_PATHS=""
            SELECTED_THEORY_SECTIONS_BLOCK=""
            SELECTED_THEORY_SECTION_LINES=""
        elif [[ "$selection_role" == "source" ]]; then
            SELECTED_SOURCE_FILE_PATHS=""
        fi
    
        if [[ "$selection_role" == "target" && ( -n "$THEORY_GUIDE_INDEX" || "${SYNC_SELECTION:-0}" == 1 ) ]]; then
            # This is one collection session.  Each source's Enter key only
            # confirms that source and returns to the chooser; the chooser's
            # explicit Done item is the only way to finish the session.
            selected_file_paths=""
            while true; do
                local target_kind source_options
                source_options="FILEPATH.md files"
                [[ -n "$THEORY_GUIDE_INDEX" ]] && source_options+=$'\n'"$THEORY_GUIDE_INDEX_ACTION"
                if [[ -n "$selected_file_paths$SELECTED_THEORY_SECTION_LINES" ]]; then
                    source_options+=$'\nDone'
                fi
                target_kind=$(printf '%s\n' "$source_options" |
                    rofi -dmenu -i -no-custom -p "${SYNC_SELECTION_HEADER:-Select target type:}" -matching normal) || return 1
                case "$target_kind" in
                    "$THEORY_GUIDE_INDEX_ACTION")
                        if select_theory_guide_sections; then
                            :
                        else
                            local selection_status=$?
                            ((selection_status == 2)) || return 1
                        fi
                        ;;
                    "FILEPATH.md files")
                        raw_selection=$(printf '%s\n' "$FILE_MENU_LIST" |
                            rofi -dmenu -i -no-custom -multi-select -group "$selection_label" -p "$selection_prompt" -matching normal) || return 1
                        [[ -n "$raw_selection" ]] || continue
                        while IFS= read -r selected_line; do
                            [[ -n "$selected_line" ]] || continue
                            parse_menu_line "$selected_line" selected_type selected_label target_path
                            case $'\n'"$selected_file_paths"$'\n' in
                                *$'\n'"$target_path"$'\n'*) ;;
                                *)
                                    selected_file_paths+="${selected_file_paths:+$'\n'}$target_path"
                                    SELECTED_TARGET_FILES+="${SELECTED_TARGET_FILES:+ And }$target_path"
                                    ;;
                            esac
                        done <<< "$raw_selection"
                        ;;
                    Done) break ;;
                    *) return 1 ;;
                esac
            done
            [[ -n "$SELECTED_TARGET_FILES$SELECTED_THEORY_SECTIONS_BLOCK" ]] || return 1
            SELECTED_TARGET_FILE_PATHS="$selected_file_paths"
            return 0
        fi
    
        group_label="$selection_label (Group ${SELECTION_GROUP_INDEX:-1} of ${SELECTION_GROUP_COUNT:-1})"
    
        if [[ -n "$FILE_PATH" ]]; then
            raw_selection=$(printf '%s\n' "$FILE_MENU_LIST" |
                rofi -dmenu -i -no-custom -multi-select -group "$group_label" -p "$selection_prompt" -matching normal) || return 1
            [[ -n "$raw_selection" ]] || return 1
            while IFS= read -r selected_line; do
                [[ -n "$selected_line" ]] || continue
                parse_menu_line "$selected_line" selected_type selected_label target_path
                if [[ -n "$targets" ]]; then targets+=" And $target_path"; else targets="$target_path"; fi
                selected_file_paths+="${selected_file_paths:+$'\n'}$target_path"
            done <<< "$raw_selection"
        else
            while true; do
                target_path=$(printf '%s\n' "Done" |
                    rofi -dmenu -i -p "$manual_prompt" -matching normal) || return 1
                target_path=$(trim_input "$target_path")
                [[ "$target_path" == "Done" ]] && break
                [[ -n "$target_path" ]] || return 1
    
                if [[ -n "$targets" ]]; then targets+=" And $target_path"; else targets="$target_path"; fi
                selected_file_paths+="${selected_file_paths:+$'\n'}$target_path"
            done
        fi
    
        [[ -n "$targets" ]] || return 1
        SELECTED_TARGET_FILES="$targets"
        if [[ "$selection_role" == "target" ]]; then
            SELECTED_TARGET_FILE_PATHS="$selected_file_paths"
        elif [[ "$selection_role" == "source" ]]; then
            SELECTED_SOURCE_FILE_PATHS="$selected_file_paths"
        fi
        if [[ "$selection_role" == "remove" ]]; then
            printf '%s' "$targets"
        fi
    }
    
    select_sync_entities() {
        local SYNC_SELECTION=1 SYNC_SELECTION_HEADER="$1" SYNC_ENTITY_LABEL="${2:-target}"
        local SELECTED_TARGET_FILES="" SELECTED_TARGET_FILE_PATHS=""
        local SELECTED_THEORY_SECTIONS_BLOCK="" SELECTED_THEORY_SECTION_LINES=""
        local FILE_MENU_LIST="" menu_line selected_type selected_label selected_path
    
        while IFS= read -r menu_line; do
            [[ -n "$menu_line" ]] || continue
            parse_menu_line "$menu_line" selected_type selected_label selected_path
            case "${selected_path##*/}" in README|README.md) continue ;; esac
            FILE_MENU_LIST+="${FILE_MENU_LIST:+$'\n'}$menu_line"
        done <<< "$SYNC_FILE_MENU_LIST"
    
        select_prompt_target_files "target" "$SYNC_ENTITY_LABEL" || return 1
        SYNC_SELECTED_FILES="$SELECTED_TARGET_FILE_PATHS"
        SYNC_SELECTED_SECTIONS="$SELECTED_THEORY_SECTION_LINES"
    }
    
    make_sync_entities_block() {
        local heading="$1" files="$2" sections="$3" path selected_line selected_index
        local source source_file anchor
        printf '%s\n' "$heading"
        while IFS= read -r path; do
            [[ -n "$path" ]] && printf '\n- File: `%s`\n' "$path"
        done <<< "$files"
        while IFS= read -r selected_line; do
            [[ -n "$selected_line" ]] || continue
            for selected_index in "${!THEORY_SECTION_MENU[@]}"; do
                if [[ "${THEORY_SECTION_MENU[selected_index]}" == "$selected_line" ]]; then
                    source="${THEORY_SECTION_SOURCES[selected_index]}"
                    source_file="${source%%#*}"
                    anchor="${source#*#}"
                    printf '\n- Heading: `%s`\n  Level: `%s`\n  Source file: `%s`\n' \
                        "${THEORY_SECTION_TITLES[selected_index]}" "${THEORY_SECTION_LEVELS[selected_index]}" "$source_file"
                    if [[ -n "$anchor" && "$anchor" != "$source" ]]; then
                        printf '  Anchor: `%s`\n' "$anchor"
                    fi
                    break
                fi
            done
        done <<< "$sections"
    }
    
    # TSV columns: id, base64 category, base64 name, targets, target source, references,
    # reference source, base64 body. Disabled sources use a dash.
    custom_prompt_storage() {
        else
            rm -f -- "$temporary"
            exec {lock_fd}>&-
            report_prompt_error "Could not save custom prompt."
            return 1
        fi
    }
    
    select_custom_entities() {
        local role="$1" configured="$2" options choice raw line type label path status
        local SELECTED_TARGET_FILES="" SELECTED_TARGET_FILE_PATHS="" SELECTED_THEORY_SECTIONS_BLOCK="" SELECTED_THEORY_SECTION_LINES=""
        local files=""
        while true; do
            options=""
            [[ "$configured" == FILEPATH.md || "$configured" == Both ]] && [[ -n "$FILE_PATH" ]] && options="FILEPATH.md files"
            if [[ ( "$configured" == Theory_Guide_Sections.md || "$configured" == Both ) && -n "$THEORY_GUIDE_INDEX" ]]; then
                options+="${options:+$'\n'}$THEORY_GUIDE_INDEX_ACTION"
            fi
            if [[ -z "$options" ]]; then
                report_prompt_error "No configured $role source is available in this project."
                return 1
            fi
            [[ -n "$files$SELECTED_THEORY_SECTION_LINES" ]] && options+=$'\nDone'
            choice=$(printf '%s\n' "$options" | rofi -dmenu -i -no-custom -p "Select $role type:" -matching normal) || return 1
            case "$choice" in
                "FILEPATH.md files")
                    [[ "$configured" == FILEPATH.md || "$configured" == Both ]] && [[ -n "$FILE_PATH" ]] || return 1
                    raw=$(printf '%s\n' "$FILE_MENU_LIST" | rofi -dmenu -i -no-custom -multi-select -group "$role" -p "Select $role file or Done:" -matching normal) || return 1
                    while IFS= read -r line; do
                        [[ -n "$line" ]] || continue
                        parse_menu_line "$line" type label path
                        [[ -n "$path" ]] || continue
                        case $'\n'"$files"$'\n' in *$'\n'"$path"$'\n'*) ;; *) files+="${files:+$'\n'}$path" ;; esac
                    done <<< "$raw"
                    ;;
                "$THEORY_GUIDE_INDEX_ACTION")
                    [[ "$configured" == Theory_Guide_Sections.md || "$configured" == Both ]] && [[ -n "$THEORY_GUIDE_INDEX" ]] || return 1
                    if select_theory_guide_sections; then :; else status=$?; ((status == 2)) || return 1; fi
                    ;;
                Done) [[ -n "$files$SELECTED_THEORY_SECTION_LINES" ]] || continue; break ;;
                *) return 1 ;;
            esac
        done
        CUSTOM_SELECTED_FILES="$files"
        CUSTOM_SELECTED_SECTIONS="$SELECTED_THEORY_SECTION_LINES"
    }
    
    run_prompt_with_settings() {
        local category="$1" name="$2" targets="$3" target_source="$4"
        local references="$5" reference_source="$6" body="$7" block=""
        local target_files="" target_sections="" reference_files="" reference_sections=""
        if [[ "$targets" == Yes ]]; then
            select_custom_entities targets "$target_source" || return 0
            target_files="$CUSTOM_SELECTED_FILES"; target_sections="$CUSTOM_SELECTED_SECTIONS"
            block=$(make_sync_entities_block "Editable targets (process according to the prompt body):" "$target_files" "$target_sections")
        fi
        if [[ "$references" == Yes ]]; then
            select_custom_entities references "$reference_source" || return 0
            reference_files="$CUSTOM_SELECTED_FILES"; reference_sections="$CUSTOM_SELECTED_SECTIONS"
            [[ -n "$block" ]] && block+=$'\n\n'
            block+="$(make_sync_entities_block "Read-only references (do not modify):" "$reference_files" "$reference_sections")"
        fi
        if [[ -n "$target_sections$reference_sections" ]]; then
            block+=$'\n\nTreat `Theory_Guide_Sections.md` as an index only. Locate each selected heading and anchor in `Theory_Guide.md`; restrict inspection or editing to its section range, ending before the next heading of the same or higher level. When parent and nested sections overlap, respect the explicit boundaries and process the overlap only once.'
        fi
        [[ -n "$block" ]] && body+=$'\n\n'"$block"
        local SELECTION_SUMMARY=""
        copy_and_paste_prompt "$body" 1 0
    }
    
    run_saved_prompt() {
        local selected_id="$1" id category64 name64 targets target_source references reference_source body64 body index selected=-1
        load_custom_prompts || return 0
    ✓ • 0ms

## Activity

    $ cat FILEPATH.md; rg --files --hidden -g '!README*' -g '!AGENTS.md' -g '!**/.git/**'
    # SYNTAX: TYPE | LABEL | PATH
    # LABEL: Mechanical conversion of filename snake_case to Title Case + type suffix. NEVER add subjective words like "placeholder", "temporary", or status notes.
    # TYPES: MD (docs), H (headers), CPP (sources), EXE (tests/mains), CFG (configs),  SH (Shell Script), PY (Python Script)
    # Keep exact section headers below. Append new verified project files in-place.
    
    # docs
    MD | License | LICENSE
    MD | Readme | README.md
    MD | Agents | AGENTS.md
    MD | Filepath | FILEPATH.md
    MD | State | STATE.md
    MD | Readme | prompt_picker/README.md
    MD | Readme | prompt_helper/README.md
    MD | Readme | translator/README.md
    
    # Config
    CFG | Gitignore | .gitignore
    
    # Shell Script
    SH | Prompt Picker | prompt_picker/prompt_picker.sh
    SH | Prompt Helper | prompt_helper/prompt_helper.sh
    SH | Run Translator | translator/run_translator.sh
    
    # Python Script
    PY | Picker Ui | prompt_picker/picker_ui.py
    PY | Test Picker Ui | tests/test_picker_ui.py
    PY | Test Picker Gui | tests/test_picker_gui.py
    PY | Refine Prompt | prompt_helper/refine_prompt.py
    PY | Translator | translator/translator.py
    .gitignore
    LICENSE
    FILEPATH.md
    STATE.md
    tests/test_picker_ui.py
    tests/test_git_remove.py
    tests/test_picker_gui.py
    prompt_helper/refine_prompt.py
    prompt_helper/prompt_helper.sh
    prompt_picker/prompt_picker.sh
    prompt_picker/picker_ui.py
    translator/translator.py
    translator/run_translator.sh
    ✓ • 0ms

## Activity

    $ sed -n '1,120p' prompt_picker/prompt_picker.sh; sed -n '755,965p' prompt_picker/prompt_picker.sh
    #!/usr/bin/env bash
    
    # File Path Picker & AI Prompt Generator
    # Dynamic action selection (Syntax, Logic, Refactor, Rewrite, Sync, None)
    # Standalone use: chmod +x prompt_picker.sh && ./prompt_picker.sh
    
    TARGET_FILE="FILEPATH.md"
    LEGACY_TARGET_FILES=("file_path.md" "file_path" "file_path.txt")
    SCRIPT_DIR="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"
    
    # Capture the target window once, before opening the persistent GTK window.
    if [[ -z "${PICKER_WORKER:-}" ]]; then
        export PICKER_ACTIVE_WIN
        PICKER_ACTIVE_WIN=$(xdotool getactivewindow 2>/dev/null || true)
        exec python3 "$SCRIPT_DIR/picker_ui.py" "${BASH_SOURCE[0]}"
    fi
    ACTIVE_WIN="${PICKER_ACTIVE_WIN:-}"
    
    FILE_PATH=""
    
    # Send each menu request to the persistent window. The UI replays earlier
    # answers when navigating backward, stopping before any prompt is generated.
    rofi() {
        python3 "$SCRIPT_DIR/picker_ui.py" --menu "$@"
    }
    
    trim_input() {
        local value="$1"
        value="${value#"${value%%[![:space:]]*}"}"
        value="${value%"${value##*[![:space:]]}"}"
        printf '%s' "$value"
    }
    
    # Collect one preferred inventory per directory and deduplicate resolved paths.
    declare -a INVENTORIES=()
    declare -A SEEN_INVENTORIES=() VISITED_PIDS=()
    
    find_target_in_dir() {
        local dir="$1" candidate resolved name
    
        [[ -n "$dir" && -d "$dir" ]] || return 0
        for name in "$TARGET_FILE" "${LEGACY_TARGET_FILES[@]}"; do
            candidate="$dir/$name"
            if [[ -f "$candidate" ]]; then
                resolved=$(readlink -f -- "$candidate" 2>/dev/null) || return 0
                if [[ -z "${SEEN_INVENTORIES[$resolved]+x}" ]]; then
                    SEEN_INVENTORIES["$resolved"]=1
                    INVENTORIES+=("$resolved")
                fi
                return 0
            fi
        done
    }
    
    search_pid_tree_for_targets() {
        local pid="$1" cwd child children_file
        local -a children=() child_batch=()
    
        [[ "$pid" =~ ^[0-9]+$ && -d "/proc/$pid" ]] || return 0
        [[ -z "${VISITED_PIDS[$pid]+x}" ]] || return 0
        VISITED_PIDS["$pid"]=1
    
        cwd=$(readlink -f "/proc/$pid/cwd" 2>/dev/null || true)
        find_target_in_dir "$cwd"
    
        if [[ -r "/proc/$pid/task/$pid/children" ]]; then
            for children_file in /proc/"$pid"/task/*/children; do
                child_batch=()
                { read -r -a child_batch < "$children_file"; } 2>/dev/null || true
                children+=("${child_batch[@]}")
            done
        else
            mapfile -t children < <(pgrep -P "$pid" 2>/dev/null || true)
        fi
    
        for child in "${children[@]}"; do
            search_pid_tree_for_targets "$child"
        done
    }
    
    find_target_in_dir "$PWD"
    if [[ -n "$ACTIVE_WIN" ]]; then
        WINDOW_PID=$(xdotool getwindowpid "$ACTIVE_WIN" 2>/dev/null || true)
        search_pid_tree_for_targets "$WINDOW_PID"
    fi
    find_target_in_dir "$SCRIPT_DIR"
    
    if ((${#INVENTORIES[@]} == 1)); then
        FILE_PATH="${INVENTORIES[0]}"
    elif ((${#INVENTORIES[@]} > 1)); then
        # The menu returns the original row index, including when filtered.
        INVENTORY_INDEX=$(
            for inventory in "${INVENTORIES[@]}"; do
                printf '%s — %s\n' "$(basename -- "$(dirname -- "$inventory")")" "$inventory"
            done | rofi -dmenu -i -no-custom -format i -p "Select project inventory:" -matching normal
        ) || exit 0
        [[ "$INVENTORY_INDEX" =~ ^[0-9]+$ ]] || exit 0
        ((INVENTORY_INDEX < ${#INVENTORIES[@]})) || exit 0
        FILE_PATH="${INVENTORIES[INVENTORY_INDEX]}"
    fi
    
    GIT_PROMPTS_ACTION="1. Git"
    GIT_COMMIT_CFD_ACTION="1. Commit Changes (CFD)"
    GIT_COMMIT_ACTION="2. Commit Changes"
    GIT_PUSH_ACTION="3. Push Commits"
    GIT_REMOVE_ACTION="4. Remove"
    GIT_RENAME_ACTION="5. Rename"
    GIT_MOVE_ACTION="6. Move"
    GIT_CREATE_BRANCH_ACTION="7. Create New Branch"
    GIT_SWITCH_BRANCH_ACTION="8. Switch Branch"
    GIT_DELETE_CURRENT_BRANCH_ACTION="9. Delete Current Branch"
    GIT_DELETE_NAMED_BRANCH_ACTION="10. Delete Branch"
    AGENTS_PROMPTS_ACTION="2. AGENTS.md"
    AGENTS_ACTION="Update"
    FILEPATH_PROMPTS_ACTION="3. FILEPATH.md"
    LIST_ACTION="Create/Update"
    STATE_PROMPTS_ACTION="4. STATE.md"
    CREATE_STATE_ACTION="Create"
    AGENT_REPORT_PROMPTS_ACTION="5. AGENT_REPORT.md"
    CREATE_AGENT_REPORT_ACTION="Create"
                return 1
            fi
            # Activate synchronously so the paste key cannot land in the picker.
            if ! xdotool windowactivate --sync "$ACTIVE_WIN" 2>/dev/null; then
                printf '%s\n' 'Could not focus the original window; the prompt is on the clipboard.' >&2
                return 1
            fi
            sleep 0.05
            focused_win=$(xdotool getactivewindow 2>/dev/null || true)
            if [[ "$focused_win" != "$ACTIVE_WIN" ]]; then
                printf '%s\n' 'Focus changed before paste; the prompt is on the clipboard.' >&2
                return 1
            fi
            if ! xdotool key --clearmodifiers "$paste_key" 2>/dev/null; then
                printf '%s\n' 'Could not paste the prompt; it is on the clipboard.' >&2
                return 1
            fi
        fi
    }
    
    load_theory_guide_sections() {
        local index_file="$1" line_number=0
        THEORY_SECTION_TITLES=()
        THEORY_SECTION_LEVELS=()
        THEORY_SECTION_SOURCES=()
        THEORY_SECTION_MENU=()
    
        while IFS=$'\t' read -r line_number title level source display; do
            [[ -n "$title" ]] || continue
            THEORY_SECTION_TITLES+=("$title")
            THEORY_SECTION_LEVELS+=("$level")
            THEORY_SECTION_SOURCES+=("$source")
            THEORY_SECTION_MENU+=("$display")
        done < <(python3 - "$index_file" <<'PY'
    import re
    import sys
    
    path = sys.argv[1]
    try:
        with open(path, encoding="utf-8") as stream:
            lines = stream.readlines()
    except OSError as error:
        print(f"Could not read {path}: {error}", file=sys.stderr)
        raise SystemExit(2)
    
    header_index = None
    columns = None
    for index, raw in enumerate(lines):
        stripped = raw.strip()
        if not stripped.startswith("|"):
            continue
        cells = [cell.strip() for cell in stripped.strip("|").split("|")]
        if cells and cells[0].casefold() == "section title":
            header_index, columns = index, cells
            break
    
    if header_index is None or "level" not in [cell.casefold() for cell in columns]:
        print(f"Malformed Theory Guide index: {path} has no Section Title/Level table header.", file=sys.stderr)
        raise SystemExit(2)
    
    title_column = next(i for i, cell in enumerate(columns) if cell.casefold() == "section title")
    level_column = next(i for i, cell in enumerate(columns) if cell.casefold() == "level")
    rows = []
    for number, raw in enumerate(lines[header_index + 1:], header_index + 2):
        stripped = raw.strip()
        if not stripped.startswith("|"):
            if rows:
                break
            continue
        cells = [cell.strip() for cell in stripped.strip("|").split("|")]
        if all(re.fullmatch(r":?-{3,}:?", cell) for cell in cells):
            continue
        if len(cells) <= max(title_column, level_column):
            print(f"Malformed Theory Guide index row {number}: missing required columns.", file=sys.stderr)
            raise SystemExit(2)
        if cells[0].casefold() == "section title":
            continue
        match = re.fullmatch(r"\[([^\]]+)\]\(([^)]+)\)", cells[title_column])
        level = cells[level_column]
        if not match or not re.fullmatch(r"H[1-6]", level):
            print(f"Malformed Theory Guide index row {number}: expected a linked title and heading level.", file=sys.stderr)
            raise SystemExit(2)
        title, source = match.groups()
        if not source.startswith("Theory_Guide.md#"):
            print(f"Malformed Theory Guide index row {number}: source must point into Theory_Guide.md.", file=sys.stderr)
            raise SystemExit(2)
        indent = "  " * (int(level[1]) - 2 if int(level[1]) > 2 else 0)
        display = f"{indent}{level}  {title}  [{source.split('#', 1)[1]}]"
        rows.append((number, title, level, source, display))
    
    if not rows:
        print(f"Malformed Theory Guide index: {path} contains no section rows.", file=sys.stderr)
        raise SystemExit(2)
    
    for row in rows:
        print("\t".join(map(str, row)))
    PY
        ) || return 1
        ((${#THEORY_SECTION_TITLES[@]} > 0))
    }
    
    make_theory_sections_block() {
        local selected_sections="$1"
        local selected_line selected_index first=1 source anchor source_file
        local block='Selected Theory Guide section targets (ranges in `Theory_Guide.md`):'
        while IFS= read -r selected_line; do
            [[ -n "$selected_line" ]] || continue
            for selected_index in "${!THEORY_SECTION_MENU[@]}"; do
                if [[ "${THEORY_SECTION_MENU[selected_index]}" == "$selected_line" ]]; then
                    ((first)) || block+=$'\n'
                    block+=$'\n- Heading: `'"${THEORY_SECTION_TITLES[selected_index]}"'`'
                    block+=$'\n  Level: `'"${THEORY_SECTION_LEVELS[selected_index]}"'`'
                    source="${THEORY_SECTION_SOURCES[selected_index]}"
                    source_file="${source%%#*}"
                    anchor="${source#*#}"
                    block+=$'\n  Source file: `'"$source_file"'`'
                    block+=$'\n  Anchor: `'"$anchor"'`'
                    block+=$'\n  Index link: `'"$source"'`'
                    first=0
                    break
                fi
            done
        done <<< "$selected_sections"
        block+=$'\n\nSection instructions:\n- Treat `Theory_Guide_Sections.md` as an index only. Use each exact heading and anchor above to locate its section in `Theory_Guide.md`; do not read the entire guide just to locate it.\n- Inspect only the selected heading and its contents, ending immediately before the next heading of the same or higher level.\n- Apply the selected prompt only within the selected section range(s); do not modify unselected sections or unrelated files.\n- If selected ranges overlap because both a parent and nested section were chosen, preserve the explicit selection boundaries and apply any overlapping change only once.'
        printf '%s' "$block"
    }
    
    make_selected_target_reference_block() {
        local block="" path target_path source_is_target=0
    
        if [[ -n "$SELECTED_TARGET_FILE_PATHS" ]]; then
            block='Selected target files (complete files):'
            while IFS= read -r path; do
                [[ -n "$path" ]] && block+=$'\n- `'"$path"'`'
            done <<< "$SELECTED_TARGET_FILE_PATHS"
            block+=$'\nInspect each listed file directly and make any requested edits as directed by the selected prompt.'
        fi
    
        if [[ -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]]; then
            [[ -n "$block" ]] && block+=$'\n\n'
            block+="$SELECTED_THEORY_SECTIONS_BLOCK"
        fi
    
        if [[ -n "$SELECTED_TARGET_FILE_PATHS" && -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]]; then
            block+=$'\n\nBoth groups above are intended task targets. When the task requires them to be considered together, inspect their relevant contents and keep the changes consistent; do not treat either group as context only.'
        fi
    
        if [[ -n "$SELECTED_SOURCE_FILE_PATHS" ]]; then
            [[ -n "$block" ]] && block+=$'\n\n'
            block+='Selected source files (context for the selected task):'
            while IFS= read -r path; do
                [[ -n "$path" ]] || continue
                block+=$'\n- `'"$path"'`'
                while IFS= read -r target_path; do
                    [[ "$path" == "$target_path" ]] && source_is_target=1
                done <<< "$SELECTED_TARGET_FILE_PATHS"
            done <<< "$SELECTED_SOURCE_FILE_PATHS"
            if ((source_is_target)); then
                block+=$'\nUse these source files as context for the task. Any file also listed as a target file above remains an edit target; the other source files are context only.'
            else
                block+=$'\nUse these as source/context files only; the selected target files and section ranges above define the task targets.'
            fi
        fi
    
        printf '%s' "$block"
    }
    
    make_target_selection_summary() {
        local label="$1" summary=""
    
        if [[ -n "$SELECTED_TARGET_FILES" ]]; then
            summary="$label files: $SELECTED_TARGET_FILES"
        fi
        if [[ -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]]; then
            [[ -n "$summary" ]] && summary+='; '
            summary+="$label Theory Guide sections selected"
        fi
    
        printf '%s' "$summary"
    }
    
    selected_theory_guide_file_is_targeted() {
        local path
        while IFS= read -r path; do
            [[ -n "$path" ]] || continue
            [[ "$(basename -- "$path")" == "Theory_Guide.md" ]] && return 0
        done <<< "$SELECTED_TARGET_FILE_PATHS"
        return 1
    }
    
    select_theory_guide_sections() {
        local selected_sections selected_line
        load_theory_guide_sections "$THEORY_GUIDE_INDEX" || {
            report_prompt_error "Could not load sections from $THEORY_GUIDE_INDEX. Fix the malformed index rows and try again."
            return 1
        }
        selected_sections=$(printf '%s\n' "${THEORY_SECTION_MENU[@]}" |
            rofi -dmenu -i -no-custom -multi-select -group "Theory Guide sections" -p "Select section(s) or Done:" -matching normal) || return 1
        # A successful dialog with no rows selected is an empty confirmation. Keep
        # the accumulated selection unchanged and let the source chooser continue.
        [[ -n "$selected_sections" ]] || return 2
        while IFS= read -r selected_line; do
            [[ -n "$selected_line" ]] || continue
            case $'\n'"$SELECTED_THEORY_SECTION_LINES"$'\n' in
                *$'\n'"$selected_line"$'\n'*) ;;
                *) SELECTED_THEORY_SECTION_LINES+="${SELECTED_THEORY_SECTION_LINES:+$'\n'}$selected_line" ;;
            esac
        done <<< "$selected_sections"
        SELECTED_THEORY_SECTIONS_BLOCK=$(make_theory_sections_block "$SELECTED_THEORY_SECTION_LINES") || return 1
        [[ -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]]
    }
    ✓ • 0ms

## Activity

    $ sed -n '2330,2585p' prompt_picker/prompt_picker.sh; sed -n '430,620p' prompt_picker/picker_ui.py; sed -n '820,985p' prompt_picker/picker_ui.py
            fi
    
            local saved_choice category_found=0 category_entry
            for category_entry in "${PROMPT_CATEGORIES[@]}"; do
                [[ "$chosen_action" == "$category_entry" ]] && category_found=1 && break
            done
            ((category_found)) || return 0
            saved_choice=$(show_prompt_submenu "$chosen_action:") || continue
            handle_prompt_submenu_selection "$saved_choice"
            case "$?" in
                2) return 0 ;;
                3) continue ;;
            esac
        done
    }
    
    # Generate a standard path description based on TYPE and LABEL.
    make_raw_desc() {
        local t="$1"
        local l="$2"
        local p="$3"
        local noun="file"
    
        case "$t" in
            CLASS|FUNCTION) noun="files" ;;
        esac
    
        printf '%s %s in the path: `%s`' "$l" "$noun" "$p"
    }
    
    # Build menu entries from the selected file.
    get_file_menu_list() {
        awk -F'|' '
        BEGIN { OFS = " | " }
    
        /^[[:space:]]*#/ { next }
        /^[[:space:]]*-+/ { next }
        /^[[:space:]]*=+/ { next }
        /^[[:space:]]*$/ { next }
    
        {
            gsub(/^[[:space:]]+|[[:space:]]+$/, "", $1)
            gsub(/^[[:space:]]+|[[:space:]]+$/, "", $2)
            gsub(/^[[:space:]]+|[[:space:]]+$/, "", $3)
    
            if ($1 != "" && $2 != "" && $3 != "") {
                print $1, $2, $3
            } else if ($1 != "") {
                print "<<RAW>>", $0, $0
            }
        }' "$FILE_PATH"
    }
    
    trim() {
        local -n value_ref="$1"
        value_ref="${value_ref#"${value_ref%%[![:space:]]*}"}"
        value_ref="${value_ref%"${value_ref##*[![:space:]]}"}"
    }
    
    parse_menu_line() {
        local line="$1"
        local -n type_ref="$2"
        local -n label_ref="$3"
        local -n path_ref="$4"
    
        IFS='|' read -r type_ref label_ref path_ref <<< "$line"
    
        trim "$2"
        trim "$3"
        trim "$4"
    }
    
    describe_menu_line() {
        local line="$1"
        local type label path
    
        parse_menu_line "$line" type label path
    
        if [[ "$type" == "<<RAW>>" ]]; then
            printf '%s' "$path"
        else
            make_raw_desc "$type" "$label" "$path"
        fi
    }
    
    show_remove_prompt() {
        local target_paths
    
        target_paths=$(select_prompt_target_files "remove") || return 0
        SELECTION_SUMMARY="remove (Group 1 of 1): $target_paths"
        if [[ "$target_paths" == *" And "* ]]; then
            REMOVE_MESSAGE="Safely remove the following files using \`git rm\` so Git properly stages the deletions, and verify with \`git status\`: $target_paths."
        else
            REMOVE_MESSAGE="Safely remove '$target_paths' file using \`git rm\` so Git properly stages the deletion, and verify with \`git status\`."
        fi
    
        copy_and_paste_prompt "$REMOVE_MESSAGE"
    }
    
    show_rename_prompt() {
        local selected_line current_desc target_path new_name rename_desc=""
        local next_action selected_type selected_label
    
        while true; do
            if [[ -n "$FILE_PATH" ]]; then
                selected_line=$(
                    printf '%s\n' "$FILE_MENU_LIST" |
                        rofi -dmenu -i -no-custom -p "Select file to rename:" -matching normal
                ) || exit 0
                [[ -n "$selected_line" ]] || exit 0
    
                current_desc=$(describe_menu_line "$selected_line")
                parse_menu_line "$selected_line" selected_type selected_label target_path
            else
                target_path=$(rofi -dmenu -p "Enter file path to rename:" </dev/null) || exit 0
                target_path=$(trim_input "$target_path")
                [[ -n "$target_path" ]] || exit 0
                current_desc="$target_path"
            fi
    
            new_name=$(rofi -dmenu -p "Enter new name for $target_path:" </dev/null) || exit 0
            new_name=$(trim_input "$new_name")
            [[ -n "$new_name" ]] || exit 0
    
            if [[ -n "$rename_desc" ]]; then
                rename_desc+=" And "
            fi
            rename_desc+="$current_desc to \`$new_name\`"
    
            next_action=$(
                printf '%s\n' "1. Add File" "2. Done" |
                    rofi -dmenu -i -no-custom -p "Select another file or finish:" -matching fuzzy
            )
    
            case "$next_action" in
                "1. Add File") ;;
                "2. Done") break ;;
                *) exit 0 ;;
            esac
        done
    
        RENAME_MESSAGE="Rename $rename_desc using \`git mv\` so Git tracks each rename without losing history. Then verify with \`git status\`."
        copy_and_paste_prompt "$RENAME_MESSAGE"
    }
    
    show_move_prompt() {
        local selected_line current_desc target_path new_path move_desc=""
        local next_action selected_type selected_label
    
        while true; do
            if [[ -n "$FILE_PATH" ]]; then
                selected_line=$(
                    printf '%s\n' "$FILE_MENU_LIST" |
                        rofi -dmenu -i -no-custom -p "Select file to move:" -matching normal
                ) || exit 0
                [[ -n "$selected_line" ]] || exit 0
    
                current_desc=$(describe_menu_line "$selected_line")
                parse_menu_line "$selected_line" selected_type selected_label target_path
            else
                target_path=$(rofi -dmenu -p "Enter file path to move:" </dev/null) || exit 0
                target_path=$(trim_input "$target_path")
                [[ -n "$target_path" ]] || exit 0
                current_desc="$target_path"
            fi
    
            new_path=$(rofi -dmenu -p "Enter new path for $target_path:" </dev/null) || exit 0
            new_path=$(trim_input "$new_path")
            [[ -n "$new_path" ]] || exit 0
    
            if [[ -n "$move_desc" ]]; then
                move_desc+=" And "
            fi
            move_desc+="$current_desc to \`$new_path\`"
    
            next_action=$(
                printf '%s\n' "1. Add File" "2. Done" |
                    rofi -dmenu -i -no-custom -p "Select another file or finish:" -matching fuzzy
            )
    
            case "$next_action" in
                "1. Add File") ;;
                "2. Done") break ;;
                *) exit 0 ;;
            esac
        done
    
        MOVE_MESSAGE="Move $move_desc using \`git mv\` so Git tracks each move as a rename without losing history. Then verify with \`git status\`."
        copy_and_paste_prompt "$MOVE_MESSAGE"
    }
    
    if [[ -z "$FILE_PATH" ]]; then
    
        CHOSEN_NO_LIST_ACTION=$(
            printf '%s\n' "$MAIN_PROJECT_PROMPTS_ACTION" |
                rofi -dmenu -i -no-custom -p "No file list found:" -matching fuzzy
        )
        case "$CHOSEN_NO_LIST_ACTION" in
            "$MAIN_PROJECT_PROMPTS_ACTION") show_main_project_prompts_menu || exit 1 ;;
            *) exit 0 ;;
        esac
        [[ "$PIPELINE_SELECTED" -eq 1 ]] || exit 0
    fi
    
    if [[ -n "$FILE_PATH" ]]; then
        THEORY_GUIDE_INDEX="$(dirname -- "$FILE_PATH")/Theory_Guide_Sections.md"
        [[ -f "$THEORY_GUIDE_INDEX" && -f "$(dirname -- "$FILE_PATH")/Theory_Guide.md" ]] || THEORY_GUIDE_INDEX=""
    fi
    
    # Normalize the file list once and reuse the same snapshot in every menu.
    # A new invocation reloads the list after project-list updates.
    if [[ -n "$FILE_PATH" ]]; then
        FILE_MENU_LIST=$(get_file_menu_list)
    else
        FILE_MENU_LIST=""
    fi
    select_root_files() {
        local -a items=()
        items+=("$MAIN_PROJECT_PROMPTS_ACTION")
        while IFS= read -r line; do
            [[ -n "$line" ]] && items+=("$line")
        done <<< "$FILE_MENU_LIST"
    
        printf '%s\n' "${items[@]}" |
            rofi -dmenu -i -no-custom -multi-select -multi-start 1 \
                -group "root files" -p "Select File or Action:" -matching normal
    }
    
    # The initial mixed menu uses the shared multi-selection controller for file
    # rows while Prompts remains an ordinary single-choice row.
    SELECTED_LINES=$(select_root_files) || exit 0
    [[ -n "$SELECTED_LINES" ]] || exit 0
    if [[ "$SELECTED_LINES" == "$MAIN_PROJECT_PROMPTS_ACTION" ]]; then
        show_main_project_prompts_menu || exit 1
        [[ "$PIPELINE_SELECTED" -eq 1 ]] || exit 0
    else
        while IFS= read -r SELECTED_LINE; do
            [[ -n "$SELECTED_LINE" ]] || continue
            CURRENT_DESC=$(describe_menu_line "$SELECTED_LINE")
            if [[ -n "$TARGET_DESC" ]]; then TARGET_DESC+=" And $CURRENT_DESC"; else TARGET_DESC="$CURRENT_DESC"; fi
            ((SELECTED_COUNT += 1))
        done <<< "$SELECTED_LINES"
        FINAL_PROMPT="Selected files: $TARGET_DESC."
        copy_and_paste_prompt "$FINAL_PROMPT" 0 || exit 1
        exit 0
    fi
    
    FINAL_PROMPT=""
    
    case "$CHOSEN_ACTION" in
        *"ApexFVM: The 5-Stage C++ Performance Pipeline for Project"*)
            APEXFVM_STAGES=(
                "Stage 1: Heap Memory Audit & Pre-allocation"
                "Stage 2: Reference Pass & Move Semantics Optimization"
                "Stage 3: Compile-Time Optimizations (constexpr & Inline)"
                "Stage 4: Compiler & CMake Optimization Flags"
                        self.close_window()
                    else:
                        self.reply(conn, menu_reply_value(request, previous['value']))
                    return False
                self.current = index
                self.pending = conn
                self.request = request
                args = request['arguments']
                if '-multiline' in args:
                    prompt_index = args.index('-p') + 1 if '-p' in args else len(args)
                    if prompt_index >= len(args) or args[prompt_index] != 'Prompt Body:':
                        conn.close()
                        return False
                    return self.receive_prompt_body(conn)
                self.title = args[args.index('-p') + 1] if '-p' in args else 'Select:'
                if os.environ.get('PICKER_DEBUG'):
                    print('MENU', index, self.title, request['items'], file=sys.stderr, flush=True)
                self.by_index = '-format' in args and args[args.index('-format') + 1] == 'i'
                self.multi = '-multi-select' in args
                self.multi_start = (int(args[args.index('-multi-start') + 1])
                                    if '-multi-start' in args else 0)
                self.group_info = args[args.index('-group') + 1] if '-group' in args else ''
                self.final_summary = args[args.index('-summary') + 1] if '-summary' in args else ''
                self.custom = '-no-custom' not in args
                self.fuzzy = '-matching' in args and args[args.index('-matching') + 1] == 'fuzzy'
                self.prompt_edit_records_by_row = {}
                self.prompt_edit_records = {}
                if '-prompt-edit-records' in args:
                    parsed_records = []
                    for record_line in args[args.index('-prompt-edit-records') + 1].splitlines():
                        record = decode_prompt_edit_record(record_line)
                        if (record and record['kind'] in ('custom', 'builtin') and record['id'] and
                                0 <= record['row'] < len(request['items'])):
                            parsed_records.append(record)
                    row_counts = {}
                    identity_counts = {}
                    for record in parsed_records:
                        key = (record['kind'], record['id'])
                        row_counts[record['row']] = row_counts.get(record['row'], 0) + 1
                        identity_counts[key] = identity_counts.get(key, 0) + 1
                    for record in parsed_records:
                        key = (record['kind'], record['id'])
                        if row_counts[record['row']] == 1 and identity_counts[key] == 1:
                            self.prompt_edit_records_by_row[record['row']] = record
                            self.prompt_edit_records[key] = record
                self.prompt_edit_categories = []
                if '-prompt-edit-categories' in args:
                    try:
                        category_text = base64.b64decode(
                            args[args.index('-prompt-edit-categories') + 1].encode('ascii')
                        ).decode('utf-8')
                        self.prompt_edit_categories = [item for item in category_text.splitlines() if item]
                    except (ValueError, UnicodeDecodeError):
                        self.prompt_edit_categories = []
                self.prompt_action_rows = set()
                if '-prompt-actions' in args:
                    action_rows = args[args.index('-prompt-actions') + 1].split(',')
                    self.prompt_action_rows = {
                        int(row) for row in action_rows
                        if row.isdigit() and int(row) < len(request['items'])
                    } & set(self.prompt_edit_records_by_row)
                show_prompt_actions = bool(self.prompt_action_rows)
                self.edit_column.set_visible(show_prompt_actions)
                self.delete_column.set_visible(show_prompt_actions)
                self.prompt_action_press = None
                self.label.set_text(self.title)
                if self.multi:
                    self.resize(900, max(500, self.get_size()[1]))
                if self.final_summary:
                    self.selection_label.set_text('Selections: ' + self.final_summary)
                prior_value = previous['value']
                prior_selection = prior_value if isinstance(prior_value, list) else []
                self.multi_selection = MultiSelection(request['items'], prior_selection) if self.multi else None
                if self.multi:
                    self.selection_panel.show_all()
                else:
                    self.selection_panel.hide()
                # The previous stage's TreeView rows belong to a different request.
                # Clear them before any filter-change callback can inspect their row
                # indices against this request's (possibly much shorter) item list.
                self.model.clear()
                custom_value = prior_value if self.custom and prior_value not in request['items'] else ''
                self.entry.set_text('' if self.multi else (custom_value or ''))
                self.populate(prior_value)
                self.update_selection_summary()
                self.update_buttons()
                if self.multi:
                    self.view.grab_focus()
                    self.multi_done_revealed = False
                    self.done_button.hide()
                    self.done_action.hide()
                else:
                    self.entry.grab_focus()
                return False
    
            def populate(self, preferred=None):
                if self.multi:
                    if isinstance(preferred, list):
                        preferred = preferred_multi_index(preferred)
                    elif preferred in self.request['items']:
                        preferred = self.request['items'].index(preferred)
                if preferred is None:
                    model, row = self.view.get_selection().get_selected()
                    if row is not None:
                        preferred = menu_row_value(
                            self.request['items'], int(model[row][1]),
                            by_index=self.by_index, multi=self.multi)
                text = self.entry.get_text().casefold()
                self.model.clear()
                match_row = None
                for index, item in enumerate(self.request['items']):
                    if not matches_filter(item, text, self.fuzzy):
                        continue
                    display = (self.multi_selection.display(index)
                               if self.multi and index >= self.multi_start else item)
                    has_prompt_actions = index in self.prompt_action_rows
                    record = self.prompt_edit_records_by_row.get(index)
                    row = self.model.append([
                        display, index,
                        '[Edit]' if has_prompt_actions else '',
                        '[Delete]' if has_prompt_actions else '',
                        record['kind'] if has_prompt_actions else '',
                        record['id'] if has_prompt_actions else '',
                    ])
                    value = str(index) if self.by_index else item
                    if preferred == (index if self.multi else value):
                        match_row = row
                self.view.columns_autosize()
                selection = self.view.get_selection()
                if match_row is not None:
                    selection.select_iter(match_row)
                elif len(self.model):
                    selection.select_path(Gtk.TreePath.new_from_indices([0]))
    
            def filter_changed(self, _entry):
                if hasattr(self, 'request') and self.pending:
                    self.populate()
    
            def selected_value(self):
                model, row = self.view.get_selection().get_selected()
                if row is not None:
                    return str(model[row][1]) if self.by_index else model[row][0]
                if self.custom and self.entry.get_text().strip():
                    return self.entry.get_text()
                return None
    
            def toggle_current(self):
                if not self.pending or not self.multi:
                    return
                model, row = self.view.get_selection().get_selected()
                if row is None:
                    return
                index = int(model[row][1])
                if index < self.multi_start:
                    self.accept_single()
                    return
                self.multi_selection.toggle(index)
                self.populate(index)
                self.update_selection_summary()
    
            def row_activated(self, _view, path, _column):
                model_iter = self.model.get_iter(path)
                if self.multi and int(self.model[model_iter][1]) >= self.multi_start:
                    self.toggle_current()
                else:
                    self.accept_single() if self.multi else self.accept()
    
            def prompt_action_at(self, x, y):
                hit = self.view.get_path_at_pos(int(x), int(y))
                if not hit:
                    return None
                path, column, _cell_x, _cell_y = hit
                if column == self.edit_column:
                    action = 'Edit'
                elif column == self.delete_column:
                    action = 'Delete'
                else:
                    return None
                model_iter = self.model.get_iter(path)
                kind, prompt_id = self.model[model_iter][4], self.model[model_iter][5]
                identity = (kind, prompt_id)
                if not kind or not prompt_id or identity not in self.prompt_edit_records:
                    return None
                return identity, action
    
            def prompt_action_button_press(self, _view, event):
                if event.button != 1:
                    return False
                action = self.prompt_action_at(event.x, event.y)
                if action is None:
                    self.prompt_action_press = None
                    return
    
            def update_selection_summary(self):
                if not getattr(self, 'multi', False):
                    self.selection_label.set_text(('Selections: ' + self.final_summary)
                                                   if self.final_summary else '')
                    self.done_button.set_label('Select')
                    self.done_button.set_sensitive(True)
                    return
                values = self.multi_selection.values()
                prefix = (self.group_info + ' — ') if self.group_info else ''
                error = self.multi_selection.validation_error()
                self.selection_label.set_text(
                    f'{prefix}Selected: {len(values)} file' + ('s' if len(values) != 1 else '') +
                    (f' — {error}' if error else ''))
                self.update_selection_panel()
                self.done_button.set_label('Done')
                # Keep Done focusable even when the count is invalid so Enter can
                # produce the validation message without leaving this stage.
                self.done_button.set_sensitive(True)
    
            def update_selection_panel(self):
                for child in self.selection_list.get_children():
                    self.selection_list.remove(child)
                values = self.multi_selection.panel_items()
                self.selection_empty.set_visible(not values)
                for item in values:
                    label = Gtk.Label(label=item, xalign=0)
                    label.set_line_wrap(True)
                    label.set_max_width_chars(28)
                    row = Gtk.ListBoxRow()
                    row.add(label)
                    self.selection_list.add(row)
                    row.show_all()
    
            def accept(self):
                if not self.pending:
                    return
                if self.multi:
                    error = self.multi_selection.validation_error()
                    if error:
                        self.selection_label.set_text(self.selection_label.get_text() + ' — ' + error)
                        return
                    value = self.multi_selection.values()
                    self.history.choose(self.current, self.request,
                                        sorted(self.multi_selection.selected))
                    conn, self.pending = self.pending, None
                    self.reply(conn, '\n'.join(value))
                    return
                value = self.selected_value()
                if value is None:
                    return
                self.history.choose(self.current, self.request, value)
                conn, self.pending = self.pending, None
                self.reply(conn, value)
    
            def accept_single(self):
                """Commit a non-file action row in a mixed multi-select menu."""
                if not self.pending:
                    return
                value = self.selected_value()
                if value is None:
                    return
                self.history.choose(self.current, self.request, value)
                conn, self.pending = self.pending, None
                self.reply(conn, value)
    
            def back(self):
                if self.pending and self.current > 0:
                    self.start_worker(self.current - 1)
    
            def forward(self):
                if not self.pending or self.title == 'Generate prompt:':
                    return
                # Moving forward can choose the highlighted item, but final output
                # always requires a separate explicit confirmation.
                if not self.multi:
                    self.accept()
    
            def update_buttons(self):
                self.back_button.set_sensitive(self.current > 0)
                self.forward_button.set_sensitive(self.current + 1 < len(self.history.steps))
    
            def key_pressed(self, _widget, event):
                if (self.multi and self.view.has_focus() and
                        event.state & Gdk.ModifierType.CONTROL_MASK and
                        event.keyval in (Gdk.KEY_Return, Gdk.KEY_KP_Enter)):
                    key = 'Ctrl+Return' if event.keyval == Gdk.KEY_Return else 'Ctrl+KP_Enter'
                    action = multi_key_action(
                        key, self.view.has_focus(), self.done_button.has_focus())
                    if action == 'confirm':
                        self.accept()
                        return True
                if event.state & Gdk.ModifierType.CONTROL_MASK and self.entry.has_focus():
                    if event.keyval in (Gdk.KEY_b, Gdk.KEY_f):
                        offset = -1 if event.keyval == Gdk.KEY_b else 1
                        position = max(0, self.entry.get_position() + offset)
                        self.entry.set_position(position)
                        return True
                if event.state & (Gdk.ModifierType.CONTROL_MASK | Gdk.ModifierType.MOD1_MASK):
                    return False
                if self.multi and self.done_button.has_focus():
                    if event.keyval == Gdk.KEY_Left:
                        self.view.grab_focus()
                        return True
                    if event.keyval == Gdk.KEY_Right:
                        return True
                if event.keyval == Gdk.KEY_Left:
                    self.back(); return True
                if event.keyval == Gdk.KEY_Right:
                    if self.multi and self.view.has_focus():
                        model, row = self.view.get_selection().get_selected()
                        position = model.get_path(row).get_indices()[0] if row else None
                        highlighted_item = int(model[row][1]) if row else None
                        if highlighted_item is not None and highlighted_item >= self.multi_start and multi_right_moves_to_done(
                                highlighted_item, self.multi_selection.last_selected):
                            self.multi_done_revealed = True
                            self.done_button.show()
                            self.done_action.show()
                            self.main_pane.queue_resize()
                            self.queue_resize()
                            self.present()
                            while Gtk.events_pending():
                                Gtk.main_iteration_do(False)
                            self.done_button.grab_focus()
                            return True
                    self.forward(); return True
                if event.keyval == Gdk.KEY_Escape:
                    self.close_window(); return True
                if event.keyval in (Gdk.KEY_Return, Gdk.KEY_KP_Enter):
                    if self.multi:
                        model, row = self.view.get_selection().get_selected()
                        if row is not None and int(model[row][1]) < self.multi_start:
                            self.accept_single()
                            return True
                        action = multi_key_action(
                            'Return' if event.keyval == Gdk.KEY_Return else 'KP_Enter',
                            self.view.has_focus(), self.done_button.has_focus())
                        if action == 'confirm':
                            self.accept()
                            return True
                        if action == 'toggle':
                            self.toggle_current()
                            return True
                        return False
                    else:
                        self.accept()
                    return True
                if event.keyval == Gdk.KEY_space and self.multi and self.done_button.has_focus():
                    self.accept()
                    return True
                if event.keyval in (Gdk.KEY_Up, Gdk.KEY_Down):
                    model, row = self.view.get_selection().get_selected()
                    if len(model):
                        index = model.get_path(row).get_indices()[0] if row else 0
                        direction = 1 if event.keyval == Gdk.KEY_Down else -1
                        index = wrapped_index(index, len(model), direction)
                        path = Gtk.TreePath.new_from_indices([index])
                        self.view.get_selection().select_path(path)
                        self.view.scroll_to_cell(path, None, False, 0, 0)
                    return True
                return False
    
            def close_window(self, *_args):
                if not self.closing:
                    self.closing = True
    ✓ • 0ms

## Assistant

The implementation has a notable mismatch with the stated invariant: it prefers `FILEPATH.md` but still falls back to three legacy inventory filenames during discovery. I’m checking the menu-building and tests now so the design can preserve the intended `FILEPATH.md`-only root rule explicitly and distinguish that from current behavior.

## Activity

    $ sed -n '2338,2405p' prompt_picker/prompt_picker.sh; sed -n '2525,2590p' prompt_picker/prompt_picker.sh
            handle_prompt_submenu_selection "$saved_choice"
            case "$?" in
                2) return 0 ;;
                3) continue ;;
            esac
        done
    }
    
    # Generate a standard path description based on TYPE and LABEL.
    make_raw_desc() {
        local t="$1"
        local l="$2"
        local p="$3"
        local noun="file"
    
        case "$t" in
            CLASS|FUNCTION) noun="files" ;;
        esac
    
        printf '%s %s in the path: `%s`' "$l" "$noun" "$p"
    }
    
    # Build menu entries from the selected file.
    get_file_menu_list() {
        awk -F'|' '
        BEGIN { OFS = " | " }
    
        /^[[:space:]]*#/ { next }
        /^[[:space:]]*-+/ { next }
        /^[[:space:]]*=+/ { next }
        /^[[:space:]]*$/ { next }
    
        {
            gsub(/^[[:space:]]+|[[:space:]]+$/, "", $1)
            gsub(/^[[:space:]]+|[[:space:]]+$/, "", $2)
            gsub(/^[[:space:]]+|[[:space:]]+$/, "", $3)
    
            if ($1 != "" && $2 != "" && $3 != "") {
                print $1, $2, $3
            } else if ($1 != "") {
                print "<<RAW>>", $0, $0
            }
        }' "$FILE_PATH"
    }
    
    trim() {
        local -n value_ref="$1"
        value_ref="${value_ref#"${value_ref%%[![:space:]]*}"}"
        value_ref="${value_ref%"${value_ref##*[![:space:]]}"}"
    }
    
    parse_menu_line() {
        local line="$1"
        local -n type_ref="$2"
        local -n label_ref="$3"
        local -n path_ref="$4"
    
        IFS='|' read -r type_ref label_ref path_ref <<< "$line"
    
        trim "$2"
        trim "$3"
        trim "$4"
    }
    
    describe_menu_line() {
        local line="$1"
        local type label path
    
                rofi -dmenu -i -no-custom -p "No file list found:" -matching fuzzy
        )
        case "$CHOSEN_NO_LIST_ACTION" in
            "$MAIN_PROJECT_PROMPTS_ACTION") show_main_project_prompts_menu || exit 1 ;;
            *) exit 0 ;;
        esac
        [[ "$PIPELINE_SELECTED" -eq 1 ]] || exit 0
    fi
    
    if [[ -n "$FILE_PATH" ]]; then
        THEORY_GUIDE_INDEX="$(dirname -- "$FILE_PATH")/Theory_Guide_Sections.md"
        [[ -f "$THEORY_GUIDE_INDEX" && -f "$(dirname -- "$FILE_PATH")/Theory_Guide.md" ]] || THEORY_GUIDE_INDEX=""
    fi
    
    # Normalize the file list once and reuse the same snapshot in every menu.
    # A new invocation reloads the list after project-list updates.
    if [[ -n "$FILE_PATH" ]]; then
        FILE_MENU_LIST=$(get_file_menu_list)
    else
        FILE_MENU_LIST=""
    fi
    select_root_files() {
        local -a items=()
        items+=("$MAIN_PROJECT_PROMPTS_ACTION")
        while IFS= read -r line; do
            [[ -n "$line" ]] && items+=("$line")
        done <<< "$FILE_MENU_LIST"
    
        printf '%s\n' "${items[@]}" |
            rofi -dmenu -i -no-custom -multi-select -multi-start 1 \
                -group "root files" -p "Select File or Action:" -matching normal
    }
    
    # The initial mixed menu uses the shared multi-selection controller for file
    # rows while Prompts remains an ordinary single-choice row.
    SELECTED_LINES=$(select_root_files) || exit 0
    [[ -n "$SELECTED_LINES" ]] || exit 0
    if [[ "$SELECTED_LINES" == "$MAIN_PROJECT_PROMPTS_ACTION" ]]; then
        show_main_project_prompts_menu || exit 1
        [[ "$PIPELINE_SELECTED" -eq 1 ]] || exit 0
    else
        while IFS= read -r SELECTED_LINE; do
            [[ -n "$SELECTED_LINE" ]] || continue
            CURRENT_DESC=$(describe_menu_line "$SELECTED_LINE")
            if [[ -n "$TARGET_DESC" ]]; then TARGET_DESC+=" And $CURRENT_DESC"; else TARGET_DESC="$CURRENT_DESC"; fi
            ((SELECTED_COUNT += 1))
        done <<< "$SELECTED_LINES"
        FINAL_PROMPT="Selected files: $TARGET_DESC."
        copy_and_paste_prompt "$FINAL_PROMPT" 0 || exit 1
        exit 0
    fi
    
    FINAL_PROMPT=""
    
    case "$CHOSEN_ACTION" in
        *"ApexFVM: The 5-Stage C++ Performance Pipeline for Project"*)
            APEXFVM_STAGES=(
                "Stage 1: Heap Memory Audit & Pre-allocation"
                "Stage 2: Reference Pass & Move Semantics Optimization"
                "Stage 3: Compile-Time Optimizations (constexpr & Inline)"
                "Stage 4: Compiler & CMake Optimization Flags"
                "Stage 5: Cache Locality & Data Layout Optimization"
            )
    
            CHOSEN_STAGE=$(
                printf '%s\n' "${APEXFVM_STAGES[@]}" |
    ✓ • 0ms

## Activity

    $ sed -n '1060,1120p' prompt_picker/prompt_picker.sh; sed -n '1740,1810p' prompt_picker/prompt_picker.sh; sed -n '2240,2315p' prompt_picker/prompt_picker.sh
            done
        fi
    
        [[ -n "$targets" ]] || return 1
        SELECTED_TARGET_FILES="$targets"
        if [[ "$selection_role" == "target" ]]; then
            SELECTED_TARGET_FILE_PATHS="$selected_file_paths"
        elif [[ "$selection_role" == "source" ]]; then
            SELECTED_SOURCE_FILE_PATHS="$selected_file_paths"
        fi
        if [[ "$selection_role" == "remove" ]]; then
            printf '%s' "$targets"
        fi
    }
    
    select_sync_entities() {
        local SYNC_SELECTION=1 SYNC_SELECTION_HEADER="$1" SYNC_ENTITY_LABEL="${2:-target}"
        local SELECTED_TARGET_FILES="" SELECTED_TARGET_FILE_PATHS=""
        local SELECTED_THEORY_SECTIONS_BLOCK="" SELECTED_THEORY_SECTION_LINES=""
        local FILE_MENU_LIST="" menu_line selected_type selected_label selected_path
    
        while IFS= read -r menu_line; do
            [[ -n "$menu_line" ]] || continue
            parse_menu_line "$menu_line" selected_type selected_label selected_path
            case "${selected_path##*/}" in README|README.md) continue ;; esac
            FILE_MENU_LIST+="${FILE_MENU_LIST:+$'\n'}$menu_line"
        done <<< "$SYNC_FILE_MENU_LIST"
    
        select_prompt_target_files "target" "$SYNC_ENTITY_LABEL" || return 1
        SYNC_SELECTED_FILES="$SELECTED_TARGET_FILE_PATHS"
        SYNC_SELECTED_SECTIONS="$SELECTED_THEORY_SECTION_LINES"
    }
    
    make_sync_entities_block() {
        local heading="$1" files="$2" sections="$3" path selected_line selected_index
        local source source_file anchor
        printf '%s\n' "$heading"
        while IFS= read -r path; do
            [[ -n "$path" ]] && printf '\n- File: `%s`\n' "$path"
        done <<< "$files"
        while IFS= read -r selected_line; do
            [[ -n "$selected_line" ]] || continue
            for selected_index in "${!THEORY_SECTION_MENU[@]}"; do
                if [[ "${THEORY_SECTION_MENU[selected_index]}" == "$selected_line" ]]; then
                    source="${THEORY_SECTION_SOURCES[selected_index]}"
                    source_file="${source%%#*}"
                    anchor="${source#*#}"
                    printf '\n- Heading: `%s`\n  Level: `%s`\n  Source file: `%s`\n' \
                        "${THEORY_SECTION_TITLES[selected_index]}" "${THEORY_SECTION_LEVELS[selected_index]}" "$source_file"
                    if [[ -n "$anchor" && "$anchor" != "$source" ]]; then
                        printf '  Anchor: `%s`\n' "$anchor"
                    fi
                    break
                fi
            done
        done <<< "$sections"
    }
    
    # TSV columns: id, base64 category, base64 name, targets, target source, references,
    # reference source, base64 body. Disabled sources use a dash.
    custom_prompt_storage() {
            exec {lock_fd}>&-
            report_prompt_error "Could not save custom prompt."
            return 1
        fi
    }
    
    select_custom_entities() {
        local role="$1" configured="$2" options choice raw line type label path status
        local SELECTED_TARGET_FILES="" SELECTED_TARGET_FILE_PATHS="" SELECTED_THEORY_SECTIONS_BLOCK="" SELECTED_THEORY_SECTION_LINES=""
        local files=""
        while true; do
            options=""
            [[ "$configured" == FILEPATH.md || "$configured" == Both ]] && [[ -n "$FILE_PATH" ]] && options="FILEPATH.md files"
            if [[ ( "$configured" == Theory_Guide_Sections.md || "$configured" == Both ) && -n "$THEORY_GUIDE_INDEX" ]]; then
                options+="${options:+$'\n'}$THEORY_GUIDE_INDEX_ACTION"
            fi
            if [[ -z "$options" ]]; then
                report_prompt_error "No configured $role source is available in this project."
                return 1
            fi
            [[ -n "$files$SELECTED_THEORY_SECTION_LINES" ]] && options+=$'\nDone'
            choice=$(printf '%s\n' "$options" | rofi -dmenu -i -no-custom -p "Select $role type:" -matching normal) || return 1
            case "$choice" in
                "FILEPATH.md files")
                    [[ "$configured" == FILEPATH.md || "$configured" == Both ]] && [[ -n "$FILE_PATH" ]] || return 1
                    raw=$(printf '%s\n' "$FILE_MENU_LIST" | rofi -dmenu -i -no-custom -multi-select -group "$role" -p "Select $role file or Done:" -matching normal) || return 1
                    while IFS= read -r line; do
                        [[ -n "$line" ]] || continue
                        parse_menu_line "$line" type label path
                        [[ -n "$path" ]] || continue
                        case $'\n'"$files"$'\n' in *$'\n'"$path"$'\n'*) ;; *) files+="${files:+$'\n'}$path" ;; esac
                    done <<< "$raw"
                    ;;
                "$THEORY_GUIDE_INDEX_ACTION")
                    [[ "$configured" == Theory_Guide_Sections.md || "$configured" == Both ]] && [[ -n "$THEORY_GUIDE_INDEX" ]] || return 1
                    if select_theory_guide_sections; then :; else status=$?; ((status == 2)) || return 1; fi
                    ;;
                Done) [[ -n "$files$SELECTED_THEORY_SECTION_LINES" ]] || continue; break ;;
                *) return 1 ;;
            esac
        done
        CUSTOM_SELECTED_FILES="$files"
        CUSTOM_SELECTED_SECTIONS="$SELECTED_THEORY_SECTION_LINES"
    }
    
    run_prompt_with_settings() {
        local category="$1" name="$2" targets="$3" target_source="$4"
        local references="$5" reference_source="$6" body="$7" block=""
        local target_files="" target_sections="" reference_files="" reference_sections=""
        if [[ "$targets" == Yes ]]; then
            select_custom_entities targets "$target_source" || return 0
            target_files="$CUSTOM_SELECTED_FILES"; target_sections="$CUSTOM_SELECTED_SECTIONS"
            block=$(make_sync_entities_block "Editable targets (process according to the prompt body):" "$target_files" "$target_sections")
        fi
        if [[ "$references" == Yes ]]; then
            select_custom_entities references "$reference_source" || return 0
            reference_files="$CUSTOM_SELECTED_FILES"; reference_sections="$CUSTOM_SELECTED_SECTIONS"
            [[ -n "$block" ]] && block+=$'\n\n'
            block+="$(make_sync_entities_block "Read-only references (do not modify):" "$reference_files" "$reference_sections")"
        fi
        if [[ -n "$target_sections$reference_sections" ]]; then
            block+=$'\n\nTreat `Theory_Guide_Sections.md` as an index only. Locate each selected heading and anchor in `Theory_Guide.md`; restrict inspection or editing to its section range, ending before the next heading of the same or higher level. When parent and nested sections overlap, respect the explicit boundaries and process the overlap only once.'
        fi
        [[ -n "$block" ]] && body+=$'\n\n'"$block"
        local SELECTION_SUMMARY=""
        copy_and_paste_prompt "$body" 1 0
    }
    
    run_saved_prompt() {
        local selected_id="$1" id category64 name64 targets target_source references reference_source body64 body index selected=-1
        load_custom_prompts || return 0
    show_main_project_prompts_menu() {
        local chosen_action
        local file_path
        local -a menu_options=()
    
        while true; do
            load_custom_prompts || return 0
            list_prompt_categories || return 0
            menu_options=("${PROMPT_CATEGORIES[@]}" "Add Prompt")
            if ((${#BUILTIN_HIDDEN_IDS[@]})); then
                menu_options+=("$RESTORE_HIDDEN_PROMPTS_ACTION")
            fi
            chosen_action=$(
                printf '%s\n' "${menu_options[@]}" |
                    rofi -dmenu -i -no-custom -p "Prompts:" -matching fuzzy
            ) || return 0
            [[ -n "$chosen_action" ]] || return 0
            PROMPT_CATEGORY="$chosen_action"
            if [[ "$chosen_action" == "Add Prompt" ]]; then
                add_custom_prompt
                [[ "$?" -eq 2 ]] && return 0
                continue
            fi
            if [[ "$chosen_action" == "$RESTORE_HIDDEN_PROMPTS_ACTION" ]]; then
                restore_hidden_prompt_menu || return 0
                continue
            fi
            if [[ "$chosen_action" == "$GIT_PROMPTS_ACTION" ]]; then
                show_git_prompts_menu
                [[ "$?" -eq 2 ]] && return 0
                continue
            fi
            if [[ "$chosen_action" == "$AGENTS_PROMPTS_ACTION" ]]; then
                show_agents_prompts_menu
                [[ "$?" -eq 2 ]] && return 0
                continue
            fi
    
            if [[ "$chosen_action" == "$FILEPATH_PROMPTS_ACTION" ]]; then
                show_filepath_prompts_menu
                [[ "$?" -eq 2 ]] && return 0
                continue
            fi
    
            if [[ "$chosen_action" == "$STATE_PROMPTS_ACTION" ]]; then
                show_state_prompts_menu
                [[ "$?" -eq 2 ]] && return 0
                continue
            fi
    
            if [[ "$chosen_action" == "$AGENT_REPORT_PROMPTS_ACTION" ]]; then
                show_agent_report_prompts_menu
                [[ "$?" -eq 2 ]] && return 0
                continue
            fi
    
            if [[ "$chosen_action" == "$TASK_PLAN_PROMPTS_ACTION" ]]; then
                show_task_plan_prompts_menu
                [[ "$?" -eq 2 ]] && return 0
                continue
            fi
    
            if [[ "$chosen_action" == "$MARKDOWN_PROMPTS_ACTION" ]]; then
                show_markdown_prompts_menu
                [[ "$?" -eq 2 ]] && return 0
                continue
            fi
    
            if [[ "$chosen_action" == "$CPP_PROMPTS_ACTION" ]]; then
                show_cpp_prompts_menu
                [[ "$?" -eq 2 ]] && return 0
                continue
            fi
    
            if [[ "$chosen_action" == "$CFD_PROMPTS_ACTION" ]]; then
                show_cfd_prompts_menu
    ✓ • 0ms

## Activity

    $ rg -n -C 3 'Section Title|Theory_Guide_Sections.md|FILEPATH\.md.*write_text|MD \|' tests/test_picker_ui.py tests/test_picker_gui.py tests/test_git_remove.py
    tests/test_picker_gui.py-24-        for name in ('alpha', 'beta'):
    tests/test_picker_gui.py-25-            project = self.root / name
    tests/test_picker_gui.py-26-            project.mkdir()
    tests/test_picker_gui.py:27:            (project / 'FILEPATH.md').write_text(
    tests/test_picker_gui.py:28:                f'MD | {name.title()} Entry | {name}.md\n'
    tests/test_picker_gui.py-29-                f'PY | {name.title()} Script | {name}.py\n')
    tests/test_picker_gui.py-30-            self.children.append(subprocess.Popen(['sleep', '60'], cwd=project))
    tests/test_picker_gui.py-31-        project_roots = ()
    --
    tests/test_picker_gui.py-38-            if not (available_root / 'FILEPATH.md').is_file():
    tests/test_picker_gui.py-39-                available_root = self.root / name
    tests/test_picker_gui.py-40-                available_root.mkdir()
    tests/test_picker_gui.py:41:                (available_root / 'FILEPATH.md').write_text(
    tests/test_picker_gui.py:42:                    f'MD | {name.title()} Entry | {name}.md\n')
    tests/test_picker_gui.py-43-            self.children.append(subprocess.Popen(['sleep', '60'], cwd=available_root))
    tests/test_picker_gui.py-44-        bindir = self.root / 'bin'
    tests/test_picker_gui.py-45-        bindir.mkdir()
    --
    tests/test_picker_ui.py-727-            project.mkdir()
    tests/test_picker_ui.py-728-            tool.mkdir()
    tests/test_picker_ui.py-729-            bindir.mkdir()
    tests/test_picker_ui.py:730:            (project / 'FILEPATH.md').write_text(
    tests/test_picker_ui.py:731:                'CPP | Solver | solver.cpp\nMD | Notes | notes.md\n')
    tests/test_picker_ui.py:732:            (tool / 'FILEPATH.md').write_text('MD | Other | other.md\n')
    tests/test_picker_ui.py-733-            if with_index:
    tests/test_picker_ui.py:734:                (project / 'Theory_Guide_Sections.md').write_text(
    tests/test_picker_ui.py:735:                    '| Section Title | Level | Last Updated |\n'
    tests/test_picker_ui.py-736-                    '| :--- | :---: | :---: |\n'
    tests/test_picker_ui.py-737-                    '| [Transport](Theory_Guide.md#transport) | H2 | 2026-01-01 |\n'
    tests/test_picker_ui.py-738-                    '| [Other](Theory_Guide.md#other) | H2 | 2026-01-01 |\n')
    --
    tests/test_picker_ui.py-808-                        elif title == 'AGENTS.md:':
    tests/test_picker_ui.py-809-                            answer = '0'
    tests/test_picker_ui.py-810-                        elif title == 'Select target file or Done:':
    tests/test_picker_ui.py:811:                            answer = ('CPP | Solver | solver.cpp\nMD | Notes | notes.md'
    tests/test_picker_ui.py-812-                                      if target in ('theory_then_file', 'file_then_theory', 'one_source') else
    tests/test_picker_ui.py-813-                                      'CPP | Solver | solver.cpp')
    tests/test_picker_ui.py-814-                        elif title in ('Generate prompt:', 'Prompt action:'):
    --
    tests/test_picker_ui.py-867-                file_request = next(request for request in requests
    tests/test_picker_ui.py-868-                                    if 'Select target file or Done:' in request['arguments'])
    tests/test_picker_ui.py-869-                self.assertEqual(file_request['items'], ['CPP | Solver | solver.cpp',
    tests/test_picker_ui.py:870:                                                        'MD | Notes | notes.md'])
    tests/test_picker_ui.py-871-                self.assertIn('solver.cpp', output)
    tests/test_picker_ui.py-872-                self.assertNotIn('Selected target section(s)', output)
    tests/test_picker_ui.py-873-
    --
    tests/test_picker_ui.py-920-
    tests/test_picker_ui.py-921-class PromptOutputTests(unittest.TestCase):
    tests/test_picker_ui.py-922-    script = Path(__file__).resolve().parents[1] / 'prompt_picker' / 'prompt_picker.sh'
    tests/test_picker_ui.py:923:    inventory = ('MD | Readme | README.md\n'
    tests/test_picker_ui.py-924-                 'PY | Picker UI | prompt_picker/picker_ui.py\n'
    tests/test_picker_ui.py-925-                 'SH | Picker Script | prompt_picker/prompt_picker.sh\n')
    tests/test_picker_ui.py-926-
    --
    tests/test_picker_ui.py-941-        with tempfile.TemporaryDirectory(prefix='picker-output-test-') as tmp:
    tests/test_picker_ui.py-942-            root = Path(tmp)
    tests/test_picker_ui.py-943-            if with_inventory:
    tests/test_picker_ui.py:944:                (root / 'FILEPATH.md').write_text(self.inventory)
    tests/test_picker_ui.py-945-            script_copy = root / 'prompt_picker.sh'
    tests/test_picker_ui.py-946-            shutil.copyfile(self.script, script_copy)
    tests/test_picker_ui.py-947-            shutil.copyfile(self.script.with_name('picker_ui.py'), root / 'picker_ui.py')
    --
    tests/test_picker_ui.py-1061-        self.assertIn('current status', output)
    tests/test_picker_ui.py-1062-
    tests/test_picker_ui.py-1063-    def test_single_file_prompt_contains_selected_path(self):
    tests/test_picker_ui.py:1064:        output = self.run_prompt('8. Fix Markdown', groups=[['MD | Readme | README.md']])
    tests/test_picker_ui.py-1065-        self.assertIn('TARGET FILE PATHS: README.md', output)
    tests/test_picker_ui.py-1066-
    tests/test_picker_ui.py-1067-    def test_multi_file_one_group_contains_all_selected_paths(self):
    tests/test_picker_ui.py-1068-        output = self.run_prompt('18. Backup File', groups=[[
    tests/test_picker_ui.py:1069:            'MD | Readme | README.md', 'PY | Picker UI | prompt_picker/picker_ui.py']])
    tests/test_picker_ui.py-1070-        self.assertIn('Target file:\nREADME.md', output)
    tests/test_picker_ui.py-1071-        self.assertIn('Target file:\nprompt_picker/picker_ui.py', output)
    tests/test_picker_ui.py-1072-
    tests/test_picker_ui.py-1073-    def test_root_inventory_uses_shared_multi_select_and_commits_multiple_files(self):
    tests/test_picker_ui.py:1074:        root_files = ['MD | Readme | README.md',
    tests/test_picker_ui.py-1075-                      'PY | Picker UI | prompt_picker/picker_ui.py']
    tests/test_picker_ui.py-1076-        output = self.run_prompt('', root_files=root_files)
    tests/test_picker_ui.py-1077-        self.assertIn('Selected files:', output)
    --
    tests/test_picker_ui.py-1079-        self.assertIn('prompt_picker/picker_ui.py', output)
    tests/test_picker_ui.py-1080-
    tests/test_picker_ui.py-1081-    def test_root_inventory_single_file_commits_without_another_menu(self):
    tests/test_picker_ui.py:1082:        output = self.run_prompt('', root_files=['MD | Readme | README.md'])
    tests/test_picker_ui.py-1083-        self.assertIn('Selected files: Readme file in the path: `README.md`.', output)
    tests/test_picker_ui.py-1084-
    tests/test_picker_ui.py-1085-    def test_clipboard_failure_still_prints_prompt_and_reports_error(self):
    --
    tests/test_picker_ui.py-1115-                 target_sections=(), reference_files=(), reference_sections=()):
    tests/test_picker_ui.py-1116-        with tempfile.TemporaryDirectory(prefix='picker-sync-test-') as directory:
    tests/test_picker_ui.py-1117-            root = Path(directory)
    tests/test_picker_ui.py:1118:            (root / 'FILEPATH.md').write_text(
    tests/test_picker_ui.py-1119-                'CPP | First | first.cpp\nCPP | Second | second.cpp\n'
    tests/test_picker_ui.py:1120:                'MD | Hidden | nested/README.md\n')
    tests/test_picker_ui.py:1121:            (root / 'Theory_Guide_Sections.md').write_text(
    tests/test_picker_ui.py:1122:                '| Section Title | Level |\n| --- | --- |\n'
    tests/test_picker_ui.py-1123-                '| [Alpha](Theory_Guide.md#alpha) | H2 |\n'
    tests/test_picker_ui.py-1124-                '| [Beta](Theory_Guide.md#beta) | H3 |\n')
    tests/test_picker_ui.py-1125-            (root / 'Theory_Guide.md').write_text(
    ✓ • 0ms

## Activity

    $ sed -n '1,125p' prompt_picker/picker_ui.py; sed -n '440,530p' prompt_picker/picker_ui.py; sed -n '580,650p' prompt_picker/picker_ui.py; sed -n '900,985p' prompt_picker/picker_ui.py
    #!/usr/bin/env python3
    """Persistent GTK front end for the Bash picker's menu requests."""
    import base64
    import json
    import os
    import signal
    import socket
    import subprocess
    import sys
    import tempfile
    import threading
    
    
    def menu_client(arguments):
        request = {'arguments': arguments, 'items': sys.stdin.read().splitlines(),
                   'generation': os.environ['PICKER_GENERATION']}
        with socket.socket(socket.AF_UNIX, socket.SOCK_STREAM) as client:
            client.connect(os.environ['PICKER_SOCKET'])
            stream = client.makefile('rwb')
            stream.write((json.dumps(request) + '\n').encode())
            stream.flush()
            response = stream.readline()
            if not response:
                return 1
            reply = json.loads(response)
        if reply.get('cancel'):
            return 1
        print(reply['value'])
        return 0
    
    
    class History:
        """Menu stages and committed choices; later stages depend on earlier choices."""
        def __init__(self):
            self.steps = []
    
        def prepare(self, index, request):
            signature = (request['arguments'], request['items'])
            if index < len(self.steps) and self.steps[index]['signature'] != signature:
                del self.steps[index:]
            if index == len(self.steps):
                self.steps.append({'signature': signature, 'value': None})
            return self.steps[index]
    
        def choose(self, index, request, value):
            step = self.prepare(index, request)
            if step['value'] != value:
                del self.steps[index + 1:]
                step['value'] = value
    
    
    def menu_reply_value(request, value):
        """Turn stored multi-row indices back into the shell menu's line format."""
        if isinstance(value, list):
            return '\n'.join(request['items'][row] for row in value)
        return value
    
    
    def matches_filter(item, text, fuzzy=False):
        item, text = item.casefold(), text.casefold()
        if not fuzzy:
            return text in item
        for word in text.split():
            remaining = iter(item)
            if not all(any(char == candidate for candidate in remaining) for char in word):
                return False
        return True
    
    
    def wrapped_index(index, count, direction):
        """Return the next visible-row index, wrapping within ``count`` rows."""
        if count <= 0:
            return None
        if count == 1:
            return 0
        return (index + direction) % count
    
    
    class MultiSelection:
        """A stable selection of original menu rows, independent of filtering."""
        def __init__(self, items, selected=None, minimum=1, maximum=None):
            self.items = list(items)
            selected = list(selected or [])
            self.selected = set(selected)
            self.last_selected = selected[-1] if selected else None
            self.minimum = minimum
            self.maximum = maximum
    
        def toggle(self, index):
            if index in self.selected:
                self.selected.remove(index)
                if index == self.last_selected:
                    self.last_selected = max(self.selected) if self.selected else None
            else:
                self.selected.add(index)
                self.last_selected = index
    
        def visible(self, text='', fuzzy=False):
            return [(index, item) for index, item in enumerate(self.items)
                    if matches_filter(item, text, fuzzy)]
    
        def values(self):
            return [item for index, item in enumerate(self.items) if index in self.selected]
    
        def panel_items(self):
            return self.values()
    
        def panel_empty_message(self):
            return 'No files selected' if not self.selected else ''
    
        def display(self, index):
            marker = '✓  ' if index in self.selected else '□  '
            return marker + self.items[index]
    
        def validation_error(self):
            count = len(self.selected)
            if count < self.minimum:
                return f"Select at least {self.minimum} file{'s' if self.minimum != 1 else ''}."
            if self.maximum is not None and count > self.maximum:
                return f"Select no more than {self.maximum} file{'s' if self.maximum != 1 else ''}."
            return None
    
    
    def multi_key_action(key, list_focused, done_focused):
        """Return the multi-select action for a key and its current focus target."""
                    if prompt_index >= len(args) or args[prompt_index] != 'Prompt Body:':
                        conn.close()
                        return False
                    return self.receive_prompt_body(conn)
                self.title = args[args.index('-p') + 1] if '-p' in args else 'Select:'
                if os.environ.get('PICKER_DEBUG'):
                    print('MENU', index, self.title, request['items'], file=sys.stderr, flush=True)
                self.by_index = '-format' in args and args[args.index('-format') + 1] == 'i'
                self.multi = '-multi-select' in args
                self.multi_start = (int(args[args.index('-multi-start') + 1])
                                    if '-multi-start' in args else 0)
                self.group_info = args[args.index('-group') + 1] if '-group' in args else ''
                self.final_summary = args[args.index('-summary') + 1] if '-summary' in args else ''
                self.custom = '-no-custom' not in args
                self.fuzzy = '-matching' in args and args[args.index('-matching') + 1] == 'fuzzy'
                self.prompt_edit_records_by_row = {}
                self.prompt_edit_records = {}
                if '-prompt-edit-records' in args:
                    parsed_records = []
                    for record_line in args[args.index('-prompt-edit-records') + 1].splitlines():
                        record = decode_prompt_edit_record(record_line)
                        if (record and record['kind'] in ('custom', 'builtin') and record['id'] and
                                0 <= record['row'] < len(request['items'])):
                            parsed_records.append(record)
                    row_counts = {}
                    identity_counts = {}
                    for record in parsed_records:
                        key = (record['kind'], record['id'])
                        row_counts[record['row']] = row_counts.get(record['row'], 0) + 1
                        identity_counts[key] = identity_counts.get(key, 0) + 1
                    for record in parsed_records:
                        key = (record['kind'], record['id'])
                        if row_counts[record['row']] == 1 and identity_counts[key] == 1:
                            self.prompt_edit_records_by_row[record['row']] = record
                            self.prompt_edit_records[key] = record
                self.prompt_edit_categories = []
                if '-prompt-edit-categories' in args:
                    try:
                        category_text = base64.b64decode(
                            args[args.index('-prompt-edit-categories') + 1].encode('ascii')
                        ).decode('utf-8')
                        self.prompt_edit_categories = [item for item in category_text.splitlines() if item]
                    except (ValueError, UnicodeDecodeError):
                        self.prompt_edit_categories = []
                self.prompt_action_rows = set()
                if '-prompt-actions' in args:
                    action_rows = args[args.index('-prompt-actions') + 1].split(',')
                    self.prompt_action_rows = {
                        int(row) for row in action_rows
                        if row.isdigit() and int(row) < len(request['items'])
                    } & set(self.prompt_edit_records_by_row)
                show_prompt_actions = bool(self.prompt_action_rows)
                self.edit_column.set_visible(show_prompt_actions)
                self.delete_column.set_visible(show_prompt_actions)
                self.prompt_action_press = None
                self.label.set_text(self.title)
                if self.multi:
                    self.resize(900, max(500, self.get_size()[1]))
                if self.final_summary:
                    self.selection_label.set_text('Selections: ' + self.final_summary)
                prior_value = previous['value']
                prior_selection = prior_value if isinstance(prior_value, list) else []
                self.multi_selection = MultiSelection(request['items'], prior_selection) if self.multi else None
                if self.multi:
                    self.selection_panel.show_all()
                else:
                    self.selection_panel.hide()
                # The previous stage's TreeView rows belong to a different request.
                # Clear them before any filter-change callback can inspect their row
                # indices against this request's (possibly much shorter) item list.
                self.model.clear()
                custom_value = prior_value if self.custom and prior_value not in request['items'] else ''
                self.entry.set_text('' if self.multi else (custom_value or ''))
                self.populate(prior_value)
                self.update_selection_summary()
                self.update_buttons()
                if self.multi:
                    self.view.grab_focus()
                    self.multi_done_revealed = False
                    self.done_button.hide()
                    self.done_action.hide()
                else:
                    self.entry.grab_focus()
                return False
    
            def populate(self, preferred=None):
                if self.multi:
                    if isinstance(preferred, list):
                        preferred = preferred_multi_index(preferred)
                    elif preferred in self.request['items']:
                        preferred = self.request['items'].index(preferred)
                if row is None:
                    return
                index = int(model[row][1])
                if index < self.multi_start:
                    self.accept_single()
                    return
                self.multi_selection.toggle(index)
                self.populate(index)
                self.update_selection_summary()
    
            def row_activated(self, _view, path, _column):
                model_iter = self.model.get_iter(path)
                if self.multi and int(self.model[model_iter][1]) >= self.multi_start:
                    self.toggle_current()
                else:
                    self.accept_single() if self.multi else self.accept()
    
            def prompt_action_at(self, x, y):
                hit = self.view.get_path_at_pos(int(x), int(y))
                if not hit:
                    return None
                path, column, _cell_x, _cell_y = hit
                if column == self.edit_column:
                    action = 'Edit'
                elif column == self.delete_column:
                    action = 'Delete'
                else:
                    return None
                model_iter = self.model.get_iter(path)
                kind, prompt_id = self.model[model_iter][4], self.model[model_iter][5]
                identity = (kind, prompt_id)
                if not kind or not prompt_id or identity not in self.prompt_edit_records:
                    return None
                return identity, action
    
            def prompt_action_button_press(self, _view, event):
                if event.button != 1:
                    return False
                action = self.prompt_action_at(event.x, event.y)
                if action is None:
                    self.prompt_action_press = None
                    return False
                self.prompt_action_press = action
                return True
    
            def prompt_action_button_release(self, _view, event):
                if self.prompt_action_press is None:
                    return False
                pressed = self.prompt_action_press
                self.prompt_action_press = None
                if event.button != 1:
                    return True
                released = self.prompt_action_at(event.x, event.y)
                if released == pressed:
                    identity, action = pressed
                    self.show_prompt_action(action, identity)
                return True
    
            def show_prompt_action(self, action, identity):
                record = self.prompt_edit_records.get(identity)
                if action == 'Edit' and record:
                    self.edit_prompt_dialog(record)
                    return
                if action == 'Delete':
                    if record and record.get('kind') in ('custom', 'builtin') and record.get('id'):
                        self.delete_prompt_dialog(record)
                        return
                    dialog = Gtk.MessageDialog(
                        transient_for=self, flags=Gtk.DialogFlags.MODAL,
                        message_type=Gtk.MessageType.WARNING, buttons=Gtk.ButtonsType.OK,
                        text='This prompt row is out of date. The prompt menu will refresh.')
                self.back_button.set_sensitive(self.current > 0)
                self.forward_button.set_sensitive(self.current + 1 < len(self.history.steps))
    
            def key_pressed(self, _widget, event):
                if (self.multi and self.view.has_focus() and
                        event.state & Gdk.ModifierType.CONTROL_MASK and
                        event.keyval in (Gdk.KEY_Return, Gdk.KEY_KP_Enter)):
                    key = 'Ctrl+Return' if event.keyval == Gdk.KEY_Return else 'Ctrl+KP_Enter'
                    action = multi_key_action(
                        key, self.view.has_focus(), self.done_button.has_focus())
                    if action == 'confirm':
                        self.accept()
                        return True
                if event.state & Gdk.ModifierType.CONTROL_MASK and self.entry.has_focus():
                    if event.keyval in (Gdk.KEY_b, Gdk.KEY_f):
                        offset = -1 if event.keyval == Gdk.KEY_b else 1
                        position = max(0, self.entry.get_position() + offset)
                        self.entry.set_position(position)
                        return True
                if event.state & (Gdk.ModifierType.CONTROL_MASK | Gdk.ModifierType.MOD1_MASK):
                    return False
                if self.multi and self.done_button.has_focus():
                    if event.keyval == Gdk.KEY_Left:
                        self.view.grab_focus()
                        return True
                    if event.keyval == Gdk.KEY_Right:
                        return True
                if event.keyval == Gdk.KEY_Left:
                    self.back(); return True
                if event.keyval == Gdk.KEY_Right:
                    if self.multi and self.view.has_focus():
                        model, row = self.view.get_selection().get_selected()
                        position = model.get_path(row).get_indices()[0] if row else None
                        highlighted_item = int(model[row][1]) if row else None
                        if highlighted_item is not None and highlighted_item >= self.multi_start and multi_right_moves_to_done(
                                highlighted_item, self.multi_selection.last_selected):
                            self.multi_done_revealed = True
                            self.done_button.show()
                            self.done_action.show()
                            self.main_pane.queue_resize()
                            self.queue_resize()
                            self.present()
                            while Gtk.events_pending():
                                Gtk.main_iteration_do(False)
                            self.done_button.grab_focus()
                            return True
                    self.forward(); return True
                if event.keyval == Gdk.KEY_Escape:
                    self.close_window(); return True
                if event.keyval in (Gdk.KEY_Return, Gdk.KEY_KP_Enter):
                    if self.multi:
                        model, row = self.view.get_selection().get_selected()
                        if row is not None and int(model[row][1]) < self.multi_start:
                            self.accept_single()
                            return True
                        action = multi_key_action(
                            'Return' if event.keyval == Gdk.KEY_Return else 'KP_Enter',
                            self.view.has_focus(), self.done_button.has_focus())
                        if action == 'confirm':
                            self.accept()
                            return True
                        if action == 'toggle':
                            self.toggle_current()
                            return True
                        return False
                    else:
                        self.accept()
                    return True
                if event.keyval == Gdk.KEY_space and self.multi and self.done_button.has_focus():
                    self.accept()
                    return True
                if event.keyval in (Gdk.KEY_Up, Gdk.KEY_Down):
                    model, row = self.view.get_selection().get_selected()
                    if len(model):
                        index = model.get_path(row).get_indices()[0] if row else 0
                        direction = 1 if event.keyval == Gdk.KEY_Down else -1
                        index = wrapped_index(index, len(model), direction)
                        path = Gtk.TreePath.new_from_indices([index])
                        self.view.get_selection().select_path(path)
                        self.view.scroll_to_cell(path, None, False, 0, 0)
                    return True
                return False
    
            def close_window(self, *_args):
                if not self.closing:
                    self.closing = True
    ✓ • 0ms

## Assistant

The two built-in sources have different selection models but both already produce references rather than embedding source contents: file items become paths, and guide items become heading/level/source/anchor metadata. I’m pinning down the relevant line ranges and test coverage before laying out a two-step extension that keeps those prompt references and current UI flow intact.

## Activity

    $ nl -ba prompt_picker/prompt_picker.sh | sed -n '1740,1810p'; nl -ba prompt_picker/prompt_picker.sh | sed -n '2340,2405p'; nl -ba prompt_picker/prompt_picker.sh | sed -n '2525,2580p'
      1740            exec {lock_fd}>&-
      1741            report_prompt_error "Could not save custom prompt."
      1742            return 1
      1743        fi
      1744    }
      1745
      1746    select_custom_entities() {
      1747        local role="$1" configured="$2" options choice raw line type label path status
      1748        local SELECTED_TARGET_FILES="" SELECTED_TARGET_FILE_PATHS="" SELECTED_THEORY_SECTIONS_BLOCK="" SELECTED_THEORY_SECTION_LINES=""
      1749        local files=""
      1750        while true; do
      1751            options=""
      1752            [[ "$configured" == FILEPATH.md || "$configured" == Both ]] && [[ -n "$FILE_PATH" ]] && options="FILEPATH.md files"
      1753            if [[ ( "$configured" == Theory_Guide_Sections.md || "$configured" == Both ) && -n "$THEORY_GUIDE_INDEX" ]]; then
      1754                options+="${options:+$'\n'}$THEORY_GUIDE_INDEX_ACTION"
      1755            fi
      1756            if [[ -z "$options" ]]; then
      1757                report_prompt_error "No configured $role source is available in this project."
      1758                return 1
      1759            fi
      1760            [[ -n "$files$SELECTED_THEORY_SECTION_LINES" ]] && options+=$'\nDone'
      1761            choice=$(printf '%s\n' "$options" | rofi -dmenu -i -no-custom -p "Select $role type:" -matching normal) || return 1
      1762            case "$choice" in
      1763                "FILEPATH.md files")
      1764                    [[ "$configured" == FILEPATH.md || "$configured" == Both ]] && [[ -n "$FILE_PATH" ]] || return 1
      1765                    raw=$(printf '%s\n' "$FILE_MENU_LIST" | rofi -dmenu -i -no-custom -multi-select -group "$role" -p "Select $role file or Done:" -matching normal) || return 1
      1766                    while IFS= read -r line; do
      1767                        [[ -n "$line" ]] || continue
      1768                        parse_menu_line "$line" type label path
      1769                        [[ -n "$path" ]] || continue
      1770                        case $'\n'"$files"$'\n' in *$'\n'"$path"$'\n'*) ;; *) files+="${files:+$'\n'}$path" ;; esac
      1771                    done <<< "$raw"
      1772                    ;;
      1773                "$THEORY_GUIDE_INDEX_ACTION")
      1774                    [[ "$configured" == Theory_Guide_Sections.md || "$configured" == Both ]] && [[ -n "$THEORY_GUIDE_INDEX" ]] || return 1
      1775                    if select_theory_guide_sections; then :; else status=$?; ((status == 2)) || return 1; fi
      1776                    ;;
      1777                Done) [[ -n "$files$SELECTED_THEORY_SECTION_LINES" ]] || continue; break ;;
      1778                *) return 1 ;;
      1779            esac
      1780        done
      1781        CUSTOM_SELECTED_FILES="$files"
      1782        CUSTOM_SELECTED_SECTIONS="$SELECTED_THEORY_SECTION_LINES"
      1783    }
      1784
      1785    run_prompt_with_settings() {
      1786        local category="$1" name="$2" targets="$3" target_source="$4"
      1787        local references="$5" reference_source="$6" body="$7" block=""
      1788        local target_files="" target_sections="" reference_files="" reference_sections=""
      1789        if [[ "$targets" == Yes ]]; then
      1790            select_custom_entities targets "$target_source" || return 0
      1791            target_files="$CUSTOM_SELECTED_FILES"; target_sections="$CUSTOM_SELECTED_SECTIONS"
      1792            block=$(make_sync_entities_block "Editable targets (process according to the prompt body):" "$target_files" "$target_sections")
      1793        fi
      1794        if [[ "$references" == Yes ]]; then
      1795            select_custom_entities references "$reference_source" || return 0
      1796            reference_files="$CUSTOM_SELECTED_FILES"; reference_sections="$CUSTOM_SELECTED_SECTIONS"
      1797            [[ -n "$block" ]] && block+=$'\n\n'
      1798            block+="$(make_sync_entities_block "Read-only references (do not modify):" "$reference_files" "$reference_sections")"
      1799        fi
      1800        if [[ -n "$target_sections$reference_sections" ]]; then
      1801            block+=$'\n\nTreat `Theory_Guide_Sections.md` as an index only. Locate each selected heading and anchor in `Theory_Guide.md`; restrict inspection or editing to its section range, ending before the next heading of the same or higher level. When parent and nested sections overlap, respect the explicit boundaries and process the overlap only once.'
      1802        fi
      1803        [[ -n "$block" ]] && body+=$'\n\n'"$block"
      1804        local SELECTION_SUMMARY=""
      1805        copy_and_paste_prompt "$body" 1 0
      1806    }
      1807
      1808    run_saved_prompt() {
      1809        local selected_id="$1" id category64 name64 targets target_source references reference_source body64 body index selected=-1
      1810        load_custom_prompts || return 0
      2340                2) return 0 ;;
      2341                3) continue ;;
      2342            esac
      2343        done
      2344    }
      2345
      2346    # Generate a standard path description based on TYPE and LABEL.
      2347    make_raw_desc() {
      2348        local t="$1"
      2349        local l="$2"
      2350        local p="$3"
      2351        local noun="file"
      2352
      2353        case "$t" in
      2354            CLASS|FUNCTION) noun="files" ;;
      2355        esac
      2356
      2357        printf '%s %s in the path: `%s`' "$l" "$noun" "$p"
      2358    }
      2359
      2360    # Build menu entries from the selected file.
      2361    get_file_menu_list() {
      2362        awk -F'|' '
      2363        BEGIN { OFS = " | " }
      2364
      2365        /^[[:space:]]*#/ { next }
      2366        /^[[:space:]]*-+/ { next }
      2367        /^[[:space:]]*=+/ { next }
      2368        /^[[:space:]]*$/ { next }
      2369
      2370        {
      2371            gsub(/^[[:space:]]+|[[:space:]]+$/, "", $1)
      2372            gsub(/^[[:space:]]+|[[:space:]]+$/, "", $2)
      2373            gsub(/^[[:space:]]+|[[:space:]]+$/, "", $3)
      2374
      2375            if ($1 != "" && $2 != "" && $3 != "") {
      2376                print $1, $2, $3
      2377            } else if ($1 != "") {
      2378                print "<<RAW>>", $0, $0
      2379            }
      2380        }' "$FILE_PATH"
      2381    }
      2382
      2383    trim() {
      2384        local -n value_ref="$1"
      2385        value_ref="${value_ref#"${value_ref%%[![:space:]]*}"}"
      2386        value_ref="${value_ref%"${value_ref##*[![:space:]]}"}"
      2387    }
      2388
      2389    parse_menu_line() {
      2390        local line="$1"
      2391        local -n type_ref="$2"
      2392        local -n label_ref="$3"
      2393        local -n path_ref="$4"
      2394
      2395        IFS='|' read -r type_ref label_ref path_ref <<< "$line"
      2396
      2397        trim "$2"
      2398        trim "$3"
      2399        trim "$4"
      2400    }
      2401
      2402    describe_menu_line() {
      2403        local line="$1"
      2404        local type label path
      2405
      2525                rofi -dmenu -i -no-custom -p "No file list found:" -matching fuzzy
      2526        )
      2527        case "$CHOSEN_NO_LIST_ACTION" in
      2528            "$MAIN_PROJECT_PROMPTS_ACTION") show_main_project_prompts_menu || exit 1 ;;
      2529            *) exit 0 ;;
      2530        esac
      2531        [[ "$PIPELINE_SELECTED" -eq 1 ]] || exit 0
      2532    fi
      2533
      2534    if [[ -n "$FILE_PATH" ]]; then
      2535        THEORY_GUIDE_INDEX="$(dirname -- "$FILE_PATH")/Theory_Guide_Sections.md"
      2536        [[ -f "$THEORY_GUIDE_INDEX" && -f "$(dirname -- "$FILE_PATH")/Theory_Guide.md" ]] || THEORY_GUIDE_INDEX=""
      2537    fi
      2538
      2539    # Normalize the file list once and reuse the same snapshot in every menu.
      2540    # A new invocation reloads the list after project-list updates.
      2541    if [[ -n "$FILE_PATH" ]]; then
      2542        FILE_MENU_LIST=$(get_file_menu_list)
      2543    else
      2544        FILE_MENU_LIST=""
      2545    fi
      2546    select_root_files() {
      2547        local -a items=()
      2548        items+=("$MAIN_PROJECT_PROMPTS_ACTION")
      2549        while IFS= read -r line; do
      2550            [[ -n "$line" ]] && items+=("$line")
      2551        done <<< "$FILE_MENU_LIST"
      2552
      2553        printf '%s\n' "${items[@]}" |
      2554            rofi -dmenu -i -no-custom -multi-select -multi-start 1 \
      2555                -group "root files" -p "Select File or Action:" -matching normal
      2556    }
      2557
      2558    # The initial mixed menu uses the shared multi-selection controller for file
      2559    # rows while Prompts remains an ordinary single-choice row.
      2560    SELECTED_LINES=$(select_root_files) || exit 0
      2561    [[ -n "$SELECTED_LINES" ]] || exit 0
      2562    if [[ "$SELECTED_LINES" == "$MAIN_PROJECT_PROMPTS_ACTION" ]]; then
      2563        show_main_project_prompts_menu || exit 1
      2564        [[ "$PIPELINE_SELECTED" -eq 1 ]] || exit 0
      2565    else
      2566        while IFS= read -r SELECTED_LINE; do
      2567            [[ -n "$SELECTED_LINE" ]] || continue
      2568            CURRENT_DESC=$(describe_menu_line "$SELECTED_LINE")
      2569            if [[ -n "$TARGET_DESC" ]]; then TARGET_DESC+=" And $CURRENT_DESC"; else TARGET_DESC="$CURRENT_DESC"; fi
      2570            ((SELECTED_COUNT += 1))
      2571        done <<< "$SELECTED_LINES"
      2572        FINAL_PROMPT="Selected files: $TARGET_DESC."
      2573        copy_and_paste_prompt "$FINAL_PROMPT" 0 || exit 1
      2574        exit 0
      2575    fi
      2576
      2577    FINAL_PROMPT=""
      2578
      2579    case "$CHOSEN_ACTION" in
      2580        *"ApexFVM: The 5-Stage C++ Performance Pipeline for Project"*)
    ✓ • 0ms

## Activity

    $ nl -ba prompt_picker/picker_ui.py | sed -n '59,150p'; nl -ba prompt_picker/picker_ui.py | sed -n '440,590p'; nl -ba prompt_picker/picker_ui.py | sed -n '820,985p'
        59    def matches_filter(item, text, fuzzy=False):
        60        item, text = item.casefold(), text.casefold()
        61        if not fuzzy:
        62            return text in item
        63        for word in text.split():
        64            remaining = iter(item)
        65            if not all(any(char == candidate for candidate in remaining) for char in word):
        66                return False
        67        return True
        68
        69
        70    def wrapped_index(index, count, direction):
        71        """Return the next visible-row index, wrapping within ``count`` rows."""
        72        if count <= 0:
        73            return None
        74        if count == 1:
        75            return 0
        76        return (index + direction) % count
        77
        78
        79    class MultiSelection:
        80        """A stable selection of original menu rows, independent of filtering."""
        81        def __init__(self, items, selected=None, minimum=1, maximum=None):
        82            self.items = list(items)
        83            selected = list(selected or [])
        84            self.selected = set(selected)
        85            self.last_selected = selected[-1] if selected else None
        86            self.minimum = minimum
        87            self.maximum = maximum
        88
        89        def toggle(self, index):
        90            if index in self.selected:
        91                self.selected.remove(index)
        92                if index == self.last_selected:
        93                    self.last_selected = max(self.selected) if self.selected else None
        94            else:
        95                self.selected.add(index)
        96                self.last_selected = index
        97
        98        def visible(self, text='', fuzzy=False):
        99            return [(index, item) for index, item in enumerate(self.items)
       100                    if matches_filter(item, text, fuzzy)]
       101
       102        def values(self):
       103            return [item for index, item in enumerate(self.items) if index in self.selected]
       104
       105        def panel_items(self):
       106            return self.values()
       107
       108        def panel_empty_message(self):
       109            return 'No files selected' if not self.selected else ''
       110
       111        def display(self, index):
       112            marker = '✓  ' if index in self.selected else '□  '
       113            return marker + self.items[index]
       114
       115        def validation_error(self):
       116            count = len(self.selected)
       117            if count < self.minimum:
       118                return f"Select at least {self.minimum} file{'s' if self.minimum != 1 else ''}."
       119            if self.maximum is not None and count > self.maximum:
       120                return f"Select no more than {self.maximum} file{'s' if self.maximum != 1 else ''}."
       121            return None
       122
       123
       124    def multi_key_action(key, list_focused, done_focused):
       125        """Return the multi-select action for a key and its current focus target."""
       126        if list_focused and key in ('Ctrl+Return', 'Ctrl+KP_Enter'):
       127            return 'confirm'
       128        if done_focused and key in ('Return', 'KP_Enter', 'space'):
       129            return 'confirm'
       130        if list_focused and key in ('Return', 'KP_Enter'):
       131            return 'toggle'
       132        return None
       133
       134
       135    def multi_right_moves_to_done(highlighted_item, last_selected):
       136        """Whether Right is on the row for the most recently selected file."""
       137        return highlighted_item is not None and highlighted_item == last_selected
       138
       139
       140    def preferred_multi_index(selected):
       141        """Choose a selected row as the initial highlight when restoring a group."""
       142        return selected[-1] if selected else None
       143
       144
       145    def menu_row_value(items, row_index, by_index=False, multi=False):
       146        """Resolve a highlighted row safely when a menu's item list has changed."""
       147        if row_index < 0 or row_index >= len(items):
       148            return None
       149        if multi:
       150            return row_index
       440                    if prompt_index >= len(args) or args[prompt_index] != 'Prompt Body:':
       441                        conn.close()
       442                        return False
       443                    return self.receive_prompt_body(conn)
       444                self.title = args[args.index('-p') + 1] if '-p' in args else 'Select:'
       445                if os.environ.get('PICKER_DEBUG'):
       446                    print('MENU', index, self.title, request['items'], file=sys.stderr, flush=True)
       447                self.by_index = '-format' in args and args[args.index('-format') + 1] == 'i'
       448                self.multi = '-multi-select' in args
       449                self.multi_start = (int(args[args.index('-multi-start') + 1])
       450                                    if '-multi-start' in args else 0)
       451                self.group_info = args[args.index('-group') + 1] if '-group' in args else ''
       452                self.final_summary = args[args.index('-summary') + 1] if '-summary' in args else ''
       453                self.custom = '-no-custom' not in args
       454                self.fuzzy = '-matching' in args and args[args.index('-matching') + 1] == 'fuzzy'
       455                self.prompt_edit_records_by_row = {}
       456                self.prompt_edit_records = {}
       457                if '-prompt-edit-records' in args:
       458                    parsed_records = []
       459                    for record_line in args[args.index('-prompt-edit-records') + 1].splitlines():
       460                        record = decode_prompt_edit_record(record_line)
       461                        if (record and record['kind'] in ('custom', 'builtin') and record['id'] and
       462                                0 <= record['row'] < len(request['items'])):
       463                            parsed_records.append(record)
       464                    row_counts = {}
       465                    identity_counts = {}
       466                    for record in parsed_records:
       467                        key = (record['kind'], record['id'])
       468                        row_counts[record['row']] = row_counts.get(record['row'], 0) + 1
       469                        identity_counts[key] = identity_counts.get(key, 0) + 1
       470                    for record in parsed_records:
       471                        key = (record['kind'], record['id'])
       472                        if row_counts[record['row']] == 1 and identity_counts[key] == 1:
       473                            self.prompt_edit_records_by_row[record['row']] = record
       474                            self.prompt_edit_records[key] = record
       475                self.prompt_edit_categories = []
       476                if '-prompt-edit-categories' in args:
       477                    try:
       478                        category_text = base64.b64decode(
       479                            args[args.index('-prompt-edit-categories') + 1].encode('ascii')
       480                        ).decode('utf-8')
       481                        self.prompt_edit_categories = [item for item in category_text.splitlines() if item]
       482                    except (ValueError, UnicodeDecodeError):
       483                        self.prompt_edit_categories = []
       484                self.prompt_action_rows = set()
       485                if '-prompt-actions' in args:
       486                    action_rows = args[args.index('-prompt-actions') + 1].split(',')
       487                    self.prompt_action_rows = {
       488                        int(row) for row in action_rows
       489                        if row.isdigit() and int(row) < len(request['items'])
       490                    } & set(self.prompt_edit_records_by_row)
       491                show_prompt_actions = bool(self.prompt_action_rows)
       492                self.edit_column.set_visible(show_prompt_actions)
       493                self.delete_column.set_visible(show_prompt_actions)
       494                self.prompt_action_press = None
       495                self.label.set_text(self.title)
       496                if self.multi:
       497                    self.resize(900, max(500, self.get_size()[1]))
       498                if self.final_summary:
       499                    self.selection_label.set_text('Selections: ' + self.final_summary)
       500                prior_value = previous['value']
       501                prior_selection = prior_value if isinstance(prior_value, list) else []
       502                self.multi_selection = MultiSelection(request['items'], prior_selection) if self.multi else None
       503                if self.multi:
       504                    self.selection_panel.show_all()
       505                else:
       506                    self.selection_panel.hide()
       507                # The previous stage's TreeView rows belong to a different request.
       508                # Clear them before any filter-change callback can inspect their row
       509                # indices against this request's (possibly much shorter) item list.
       510                self.model.clear()
       511                custom_value = prior_value if self.custom and prior_value not in request['items'] else ''
       512                self.entry.set_text('' if self.multi else (custom_value or ''))
       513                self.populate(prior_value)
       514                self.update_selection_summary()
       515                self.update_buttons()
       516                if self.multi:
       517                    self.view.grab_focus()
       518                    self.multi_done_revealed = False
       519                    self.done_button.hide()
       520                    self.done_action.hide()
       521                else:
       522                    self.entry.grab_focus()
       523                return False
       524
       525            def populate(self, preferred=None):
       526                if self.multi:
       527                    if isinstance(preferred, list):
       528                        preferred = preferred_multi_index(preferred)
       529                    elif preferred in self.request['items']:
       530                        preferred = self.request['items'].index(preferred)
       531                if preferred is None:
       532                    model, row = self.view.get_selection().get_selected()
       533                    if row is not None:
       534                        preferred = menu_row_value(
       535                            self.request['items'], int(model[row][1]),
       536                            by_index=self.by_index, multi=self.multi)
       537                text = self.entry.get_text().casefold()
       538                self.model.clear()
       539                match_row = None
       540                for index, item in enumerate(self.request['items']):
       541                    if not matches_filter(item, text, self.fuzzy):
       542                        continue
       543                    display = (self.multi_selection.display(index)
       544                               if self.multi and index >= self.multi_start else item)
       545                    has_prompt_actions = index in self.prompt_action_rows
       546                    record = self.prompt_edit_records_by_row.get(index)
       547                    row = self.model.append([
       548                        display, index,
       549                        '[Edit]' if has_prompt_actions else '',
       550                        '[Delete]' if has_prompt_actions else '',
       551                        record['kind'] if has_prompt_actions else '',
       552                        record['id'] if has_prompt_actions else '',
       553                    ])
       554                    value = str(index) if self.by_index else item
       555                    if preferred == (index if self.multi else value):
       556                        match_row = row
       557                self.view.columns_autosize()
       558                selection = self.view.get_selection()
       559                if match_row is not None:
       560                    selection.select_iter(match_row)
       561                elif len(self.model):
       562                    selection.select_path(Gtk.TreePath.new_from_indices([0]))
       563
       564            def filter_changed(self, _entry):
       565                if hasattr(self, 'request') and self.pending:
       566                    self.populate()
       567
       568            def selected_value(self):
       569                model, row = self.view.get_selection().get_selected()
       570                if row is not None:
       571                    return str(model[row][1]) if self.by_index else model[row][0]
       572                if self.custom and self.entry.get_text().strip():
       573                    return self.entry.get_text()
       574                return None
       575
       576            def toggle_current(self):
       577                if not self.pending or not self.multi:
       578                    return
       579                model, row = self.view.get_selection().get_selected()
       580                if row is None:
       581                    return
       582                index = int(model[row][1])
       583                if index < self.multi_start:
       584                    self.accept_single()
       585                    return
       586                self.multi_selection.toggle(index)
       587                self.populate(index)
       588                self.update_selection_summary()
       589
       590            def row_activated(self, _view, path, _column):
       820                    return
       821
       822            def update_selection_summary(self):
       823                if not getattr(self, 'multi', False):
       824                    self.selection_label.set_text(('Selections: ' + self.final_summary)
       825                                                   if self.final_summary else '')
       826                    self.done_button.set_label('Select')
       827                    self.done_button.set_sensitive(True)
       828                    return
       829                values = self.multi_selection.values()
       830                prefix = (self.group_info + ' — ') if self.group_info else ''
       831                error = self.multi_selection.validation_error()
       832                self.selection_label.set_text(
       833                    f'{prefix}Selected: {len(values)} file' + ('s' if len(values) != 1 else '') +
       834                    (f' — {error}' if error else ''))
       835                self.update_selection_panel()
       836                self.done_button.set_label('Done')
       837                # Keep Done focusable even when the count is invalid so Enter can
       838                # produce the validation message without leaving this stage.
       839                self.done_button.set_sensitive(True)
       840
       841            def update_selection_panel(self):
       842                for child in self.selection_list.get_children():
       843                    self.selection_list.remove(child)
       844                values = self.multi_selection.panel_items()
       845                self.selection_empty.set_visible(not values)
       846                for item in values:
       847                    label = Gtk.Label(label=item, xalign=0)
       848                    label.set_line_wrap(True)
       849                    label.set_max_width_chars(28)
       850                    row = Gtk.ListBoxRow()
       851                    row.add(label)
       852                    self.selection_list.add(row)
       853                    row.show_all()
       854
       855            def accept(self):
       856                if not self.pending:
       857                    return
       858                if self.multi:
       859                    error = self.multi_selection.validation_error()
       860                    if error:
       861                        self.selection_label.set_text(self.selection_label.get_text() + ' — ' + error)
       862                        return
       863                    value = self.multi_selection.values()
       864                    self.history.choose(self.current, self.request,
       865                                        sorted(self.multi_selection.selected))
       866                    conn, self.pending = self.pending, None
       867                    self.reply(conn, '\n'.join(value))
       868                    return
       869                value = self.selected_value()
       870                if value is None:
       871                    return
       872                self.history.choose(self.current, self.request, value)
       873                conn, self.pending = self.pending, None
       874                self.reply(conn, value)
       875
       876            def accept_single(self):
       877                """Commit a non-file action row in a mixed multi-select menu."""
       878                if not self.pending:
       879                    return
       880                value = self.selected_value()
       881                if value is None:
       882                    return
       883                self.history.choose(self.current, self.request, value)
       884                conn, self.pending = self.pending, None
       885                self.reply(conn, value)
       886
       887            def back(self):
       888                if self.pending and self.current > 0:
       889                    self.start_worker(self.current - 1)
       890
       891            def forward(self):
       892                if not self.pending or self.title == 'Generate prompt:':
       893                    return
       894                # Moving forward can choose the highlighted item, but final output
       895                # always requires a separate explicit confirmation.
       896                if not self.multi:
       897                    self.accept()
       898
       899            def update_buttons(self):
       900                self.back_button.set_sensitive(self.current > 0)
       901                self.forward_button.set_sensitive(self.current + 1 < len(self.history.steps))
       902
       903            def key_pressed(self, _widget, event):
       904                if (self.multi and self.view.has_focus() and
       905                        event.state & Gdk.ModifierType.CONTROL_MASK and
       906                        event.keyval in (Gdk.KEY_Return, Gdk.KEY_KP_Enter)):
       907                    key = 'Ctrl+Return' if event.keyval == Gdk.KEY_Return else 'Ctrl+KP_Enter'
       908                    action = multi_key_action(
       909                        key, self.view.has_focus(), self.done_button.has_focus())
       910                    if action == 'confirm':
       911                        self.accept()
       912                        return True
       913                if event.state & Gdk.ModifierType.CONTROL_MASK and self.entry.has_focus():
       914                    if event.keyval in (Gdk.KEY_b, Gdk.KEY_f):
       915                        offset = -1 if event.keyval == Gdk.KEY_b else 1
       916                        position = max(0, self.entry.get_position() + offset)
       917                        self.entry.set_position(position)
       918                        return True
       919                if event.state & (Gdk.ModifierType.CONTROL_MASK | Gdk.ModifierType.MOD1_MASK):
       920                    return False
       921                if self.multi and self.done_button.has_focus():
       922                    if event.keyval == Gdk.KEY_Left:
       923                        self.view.grab_focus()
       924                        return True
       925                    if event.keyval == Gdk.KEY_Right:
       926                        return True
       927                if event.keyval == Gdk.KEY_Left:
       928                    self.back(); return True
       929                if event.keyval == Gdk.KEY_Right:
       930                    if self.multi and self.view.has_focus():
       931                        model, row = self.view.get_selection().get_selected()
       932                        position = model.get_path(row).get_indices()[0] if row else None
       933                        highlighted_item = int(model[row][1]) if row else None
       934                        if highlighted_item is not None and highlighted_item >= self.multi_start and multi_right_moves_to_done(
       935                                highlighted_item, self.multi_selection.last_selected):
       936                            self.multi_done_revealed = True
       937                            self.done_button.show()
       938                            self.done_action.show()
       939                            self.main_pane.queue_resize()
       940                            self.queue_resize()
       941                            self.present()
       942                            while Gtk.events_pending():
       943                                Gtk.main_iteration_do(False)
       944                            self.done_button.grab_focus()
       945                            return True
       946                    self.forward(); return True
       947                if event.keyval == Gdk.KEY_Escape:
       948                    self.close_window(); return True
       949                if event.keyval in (Gdk.KEY_Return, Gdk.KEY_KP_Enter):
       950                    if self.multi:
       951                        model, row = self.view.get_selection().get_selected()
       952                        if row is not None and int(model[row][1]) < self.multi_start:
       953                            self.accept_single()
       954                            return True
       955                        action = multi_key_action(
       956                            'Return' if event.keyval == Gdk.KEY_Return else 'KP_Enter',
       957                            self.view.has_focus(), self.done_button.has_focus())
       958                        if action == 'confirm':
       959                            self.accept()
       960                            return True
       961                        if action == 'toggle':
       962                            self.toggle_current()
       963                            return True
       964                        return False
       965                    else:
       966                        self.accept()
       967                    return True
       968                if event.keyval == Gdk.KEY_space and self.multi and self.done_button.has_focus():
       969                    self.accept()
       970                    return True
       971                if event.keyval in (Gdk.KEY_Up, Gdk.KEY_Down):
       972                    model, row = self.view.get_selection().get_selected()
       973                    if len(model):
       974                        index = model.get_path(row).get_indices()[0] if row else 0
       975                        direction = 1 if event.keyval == Gdk.KEY_Down else -1
       976                        index = wrapped_index(index, len(model), direction)
       977                        path = Gtk.TreePath.new_from_indices([index])
       978                        self.view.get_selection().select_path(path)
       979                        self.view.scroll_to_cell(path, None, False, 0, 0)
       980                    return True
       981                return False
       982
       983            def close_window(self, *_args):
       984                if not self.closing:
       985                    self.closing = True
    ✓ • 0ms

## Activity

    $ nl -ba prompt_picker/prompt_picker.sh | sed -n '1,112p'; nl -ba prompt_picker/prompt_picker.sh | sed -n '770,965p'; nl -ba prompt_picker/prompt_picker.sh | sed -n '973,1110p'
         1    #!/usr/bin/env bash
         2
         3    # File Path Picker & AI Prompt Generator
         4    # Dynamic action selection (Syntax, Logic, Refactor, Rewrite, Sync, None)
         5    # Standalone use: chmod +x prompt_picker.sh && ./prompt_picker.sh
         6
         7    TARGET_FILE="FILEPATH.md"
         8    LEGACY_TARGET_FILES=("file_path.md" "file_path" "file_path.txt")
         9    SCRIPT_DIR="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"
        10
        11    # Capture the target window once, before opening the persistent GTK window.
        12    if [[ -z "${PICKER_WORKER:-}" ]]; then
        13        export PICKER_ACTIVE_WIN
        14        PICKER_ACTIVE_WIN=$(xdotool getactivewindow 2>/dev/null || true)
        15        exec python3 "$SCRIPT_DIR/picker_ui.py" "${BASH_SOURCE[0]}"
        16    fi
        17    ACTIVE_WIN="${PICKER_ACTIVE_WIN:-}"
        18
        19    FILE_PATH=""
        20
        21    # Send each menu request to the persistent window. The UI replays earlier
        22    # answers when navigating backward, stopping before any prompt is generated.
        23    rofi() {
        24        python3 "$SCRIPT_DIR/picker_ui.py" --menu "$@"
        25    }
        26
        27    trim_input() {
        28        local value="$1"
        29        value="${value#"${value%%[![:space:]]*}"}"
        30        value="${value%"${value##*[![:space:]]}"}"
        31        printf '%s' "$value"
        32    }
        33
        34    # Collect one preferred inventory per directory and deduplicate resolved paths.
        35    declare -a INVENTORIES=()
        36    declare -A SEEN_INVENTORIES=() VISITED_PIDS=()
        37
        38    find_target_in_dir() {
        39        local dir="$1" candidate resolved name
        40
        41        [[ -n "$dir" && -d "$dir" ]] || return 0
        42        for name in "$TARGET_FILE" "${LEGACY_TARGET_FILES[@]}"; do
        43            candidate="$dir/$name"
        44            if [[ -f "$candidate" ]]; then
        45                resolved=$(readlink -f -- "$candidate" 2>/dev/null) || return 0
        46                if [[ -z "${SEEN_INVENTORIES[$resolved]+x}" ]]; then
        47                    SEEN_INVENTORIES["$resolved"]=1
        48                    INVENTORIES+=("$resolved")
        49                fi
        50                return 0
        51            fi
        52        done
        53    }
        54
        55    search_pid_tree_for_targets() {
        56        local pid="$1" cwd child children_file
        57        local -a children=() child_batch=()
        58
        59        [[ "$pid" =~ ^[0-9]+$ && -d "/proc/$pid" ]] || return 0
        60        [[ -z "${VISITED_PIDS[$pid]+x}" ]] || return 0
        61        VISITED_PIDS["$pid"]=1
        62
        63        cwd=$(readlink -f "/proc/$pid/cwd" 2>/dev/null || true)
        64        find_target_in_dir "$cwd"
        65
        66        if [[ -r "/proc/$pid/task/$pid/children" ]]; then
        67            for children_file in /proc/"$pid"/task/*/children; do
        68                child_batch=()
        69                { read -r -a child_batch < "$children_file"; } 2>/dev/null || true
        70                children+=("${child_batch[@]}")
        71            done
        72        else
        73            mapfile -t children < <(pgrep -P "$pid" 2>/dev/null || true)
        74        fi
        75
        76        for child in "${children[@]}"; do
        77            search_pid_tree_for_targets "$child"
        78        done
        79    }
        80
        81    find_target_in_dir "$PWD"
        82    if [[ -n "$ACTIVE_WIN" ]]; then
        83        WINDOW_PID=$(xdotool getwindowpid "$ACTIVE_WIN" 2>/dev/null || true)
        84        search_pid_tree_for_targets "$WINDOW_PID"
        85    fi
        86    find_target_in_dir "$SCRIPT_DIR"
        87
        88    if ((${#INVENTORIES[@]} == 1)); then
        89        FILE_PATH="${INVENTORIES[0]}"
        90    elif ((${#INVENTORIES[@]} > 1)); then
        91        # The menu returns the original row index, including when filtered.
        92        INVENTORY_INDEX=$(
        93            for inventory in "${INVENTORIES[@]}"; do
        94                printf '%s — %s\n' "$(basename -- "$(dirname -- "$inventory")")" "$inventory"
        95            done | rofi -dmenu -i -no-custom -format i -p "Select project inventory:" -matching normal
        96        ) || exit 0
        97        [[ "$INVENTORY_INDEX" =~ ^[0-9]+$ ]] || exit 0
        98        ((INVENTORY_INDEX < ${#INVENTORIES[@]})) || exit 0
        99        FILE_PATH="${INVENTORIES[INVENTORY_INDEX]}"
       100    fi
       101
       102    GIT_PROMPTS_ACTION="1. Git"
       103    GIT_COMMIT_CFD_ACTION="1. Commit Changes (CFD)"
       104    GIT_COMMIT_ACTION="2. Commit Changes"
       105    GIT_PUSH_ACTION="3. Push Commits"
       106    GIT_REMOVE_ACTION="4. Remove"
       107    GIT_RENAME_ACTION="5. Rename"
       108    GIT_MOVE_ACTION="6. Move"
       109    GIT_CREATE_BRANCH_ACTION="7. Create New Branch"
       110    GIT_SWITCH_BRANCH_ACTION="8. Switch Branch"
       111    GIT_DELETE_CURRENT_BRANCH_ACTION="9. Delete Current Branch"
       112    GIT_DELETE_NAMED_BRANCH_ACTION="10. Delete Branch"
       770                return 1
       771            fi
       772        fi
       773    }
       774
       775    load_theory_guide_sections() {
       776        local index_file="$1" line_number=0
       777        THEORY_SECTION_TITLES=()
       778        THEORY_SECTION_LEVELS=()
       779        THEORY_SECTION_SOURCES=()
       780        THEORY_SECTION_MENU=()
       781
       782        while IFS=$'\t' read -r line_number title level source display; do
       783            [[ -n "$title" ]] || continue
       784            THEORY_SECTION_TITLES+=("$title")
       785            THEORY_SECTION_LEVELS+=("$level")
       786            THEORY_SECTION_SOURCES+=("$source")
       787            THEORY_SECTION_MENU+=("$display")
       788        done < <(python3 - "$index_file" <<'PY'
       789    import re
       790    import sys
       791
       792    path = sys.argv[1]
       793    try:
       794        with open(path, encoding="utf-8") as stream:
       795            lines = stream.readlines()
       796    except OSError as error:
       797        print(f"Could not read {path}: {error}", file=sys.stderr)
       798        raise SystemExit(2)
       799
       800    header_index = None
       801    columns = None
       802    for index, raw in enumerate(lines):
       803        stripped = raw.strip()
       804        if not stripped.startswith("|"):
       805            continue
       806        cells = [cell.strip() for cell in stripped.strip("|").split("|")]
       807        if cells and cells[0].casefold() == "section title":
       808            header_index, columns = index, cells
       809            break
       810
       811    if header_index is None or "level" not in [cell.casefold() for cell in columns]:
       812        print(f"Malformed Theory Guide index: {path} has no Section Title/Level table header.", file=sys.stderr)
       813        raise SystemExit(2)
       814
       815    title_column = next(i for i, cell in enumerate(columns) if cell.casefold() == "section title")
       816    level_column = next(i for i, cell in enumerate(columns) if cell.casefold() == "level")
       817    rows = []
       818    for number, raw in enumerate(lines[header_index + 1:], header_index + 2):
       819        stripped = raw.strip()
       820        if not stripped.startswith("|"):
       821            if rows:
       822                break
       823            continue
       824        cells = [cell.strip() for cell in stripped.strip("|").split("|")]
       825        if all(re.fullmatch(r":?-{3,}:?", cell) for cell in cells):
       826            continue
       827        if len(cells) <= max(title_column, level_column):
       828            print(f"Malformed Theory Guide index row {number}: missing required columns.", file=sys.stderr)
       829            raise SystemExit(2)
       830        if cells[0].casefold() == "section title":
       831            continue
       832        match = re.fullmatch(r"\[([^\]]+)\]\(([^)]+)\)", cells[title_column])
       833        level = cells[level_column]
       834        if not match or not re.fullmatch(r"H[1-6]", level):
       835            print(f"Malformed Theory Guide index row {number}: expected a linked title and heading level.", file=sys.stderr)
       836            raise SystemExit(2)
       837        title, source = match.groups()
       838        if not source.startswith("Theory_Guide.md#"):
       839            print(f"Malformed Theory Guide index row {number}: source must point into Theory_Guide.md.", file=sys.stderr)
       840            raise SystemExit(2)
       841        indent = "  " * (int(level[1]) - 2 if int(level[1]) > 2 else 0)
       842        display = f"{indent}{level}  {title}  [{source.split('#', 1)[1]}]"
       843        rows.append((number, title, level, source, display))
       844
       845    if not rows:
       846        print(f"Malformed Theory Guide index: {path} contains no section rows.", file=sys.stderr)
       847        raise SystemExit(2)
       848
       849    for row in rows:
       850        print("\t".join(map(str, row)))
       851    PY
       852        ) || return 1
       853        ((${#THEORY_SECTION_TITLES[@]} > 0))
       854    }
       855
       856    make_theory_sections_block() {
       857        local selected_sections="$1"
       858        local selected_line selected_index first=1 source anchor source_file
       859        local block='Selected Theory Guide section targets (ranges in `Theory_Guide.md`):'
       860        while IFS= read -r selected_line; do
       861            [[ -n "$selected_line" ]] || continue
       862            for selected_index in "${!THEORY_SECTION_MENU[@]}"; do
       863                if [[ "${THEORY_SECTION_MENU[selected_index]}" == "$selected_line" ]]; then
       864                    ((first)) || block+=$'\n'
       865                    block+=$'\n- Heading: `'"${THEORY_SECTION_TITLES[selected_index]}"'`'
       866                    block+=$'\n  Level: `'"${THEORY_SECTION_LEVELS[selected_index]}"'`'
       867                    source="${THEORY_SECTION_SOURCES[selected_index]}"
       868                    source_file="${source%%#*}"
       869                    anchor="${source#*#}"
       870                    block+=$'\n  Source file: `'"$source_file"'`'
       871                    block+=$'\n  Anchor: `'"$anchor"'`'
       872                    block+=$'\n  Index link: `'"$source"'`'
       873                    first=0
       874                    break
       875                fi
       876            done
       877        done <<< "$selected_sections"
       878        block+=$'\n\nSection instructions:\n- Treat `Theory_Guide_Sections.md` as an index only. Use each exact heading and anchor above to locate its section in `Theory_Guide.md`; do not read the entire guide just to locate it.\n- Inspect only the selected heading and its contents, ending immediately before the next heading of the same or higher level.\n- Apply the selected prompt only within the selected section range(s); do not modify unselected sections or unrelated files.\n- If selected ranges overlap because both a parent and nested section were chosen, preserve the explicit selection boundaries and apply any overlapping change only once.'
       879        printf '%s' "$block"
       880    }
       881
       882    make_selected_target_reference_block() {
       883        local block="" path target_path source_is_target=0
       884
       885        if [[ -n "$SELECTED_TARGET_FILE_PATHS" ]]; then
       886            block='Selected target files (complete files):'
       887            while IFS= read -r path; do
       888                [[ -n "$path" ]] && block+=$'\n- `'"$path"'`'
       889            done <<< "$SELECTED_TARGET_FILE_PATHS"
       890            block+=$'\nInspect each listed file directly and make any requested edits as directed by the selected prompt.'
       891        fi
       892
       893        if [[ -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]]; then
       894            [[ -n "$block" ]] && block+=$'\n\n'
       895            block+="$SELECTED_THEORY_SECTIONS_BLOCK"
       896        fi
       897
       898        if [[ -n "$SELECTED_TARGET_FILE_PATHS" && -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]]; then
       899            block+=$'\n\nBoth groups above are intended task targets. When the task requires them to be considered together, inspect their relevant contents and keep the changes consistent; do not treat either group as context only.'
       900        fi
       901
       902        if [[ -n "$SELECTED_SOURCE_FILE_PATHS" ]]; then
       903            [[ -n "$block" ]] && block+=$'\n\n'
       904            block+='Selected source files (context for the selected task):'
       905            while IFS= read -r path; do
       906                [[ -n "$path" ]] || continue
       907                block+=$'\n- `'"$path"'`'
       908                while IFS= read -r target_path; do
       909                    [[ "$path" == "$target_path" ]] && source_is_target=1
       910                done <<< "$SELECTED_TARGET_FILE_PATHS"
       911            done <<< "$SELECTED_SOURCE_FILE_PATHS"
       912            if ((source_is_target)); then
       913                block+=$'\nUse these source files as context for the task. Any file also listed as a target file above remains an edit target; the other source files are context only.'
       914            else
       915                block+=$'\nUse these as source/context files only; the selected target files and section ranges above define the task targets.'
       916            fi
       917        fi
       918
       919        printf '%s' "$block"
       920    }
       921
       922    make_target_selection_summary() {
       923        local label="$1" summary=""
       924
       925        if [[ -n "$SELECTED_TARGET_FILES" ]]; then
       926            summary="$label files: $SELECTED_TARGET_FILES"
       927        fi
       928        if [[ -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]]; then
       929            [[ -n "$summary" ]] && summary+='; '
       930            summary+="$label Theory Guide sections selected"
       931        fi
       932
       933        printf '%s' "$summary"
       934    }
       935
       936    selected_theory_guide_file_is_targeted() {
       937        local path
       938        while IFS= read -r path; do
       939            [[ -n "$path" ]] || continue
       940            [[ "$(basename -- "$path")" == "Theory_Guide.md" ]] && return 0
       941        done <<< "$SELECTED_TARGET_FILE_PATHS"
       942        return 1
       943    }
       944
       945    select_theory_guide_sections() {
       946        local selected_sections selected_line
       947        load_theory_guide_sections "$THEORY_GUIDE_INDEX" || {
       948            report_prompt_error "Could not load sections from $THEORY_GUIDE_INDEX. Fix the malformed index rows and try again."
       949            return 1
       950        }
       951        selected_sections=$(printf '%s\n' "${THEORY_SECTION_MENU[@]}" |
       952            rofi -dmenu -i -no-custom -multi-select -group "Theory Guide sections" -p "Select section(s) or Done:" -matching normal) || return 1
       953        # A successful dialog with no rows selected is an empty confirmation. Keep
       954        # the accumulated selection unchanged and let the source chooser continue.
       955        [[ -n "$selected_sections" ]] || return 2
       956        while IFS= read -r selected_line; do
       957            [[ -n "$selected_line" ]] || continue
       958            case $'\n'"$SELECTED_THEORY_SECTION_LINES"$'\n' in
       959                *$'\n'"$selected_line"$'\n'*) ;;
       960                *) SELECTED_THEORY_SECTION_LINES+="${SELECTED_THEORY_SECTION_LINES:+$'\n'}$selected_line" ;;
       961            esac
       962        done <<< "$selected_sections"
       963        SELECTED_THEORY_SECTIONS_BLOCK=$(make_theory_sections_block "$SELECTED_THEORY_SECTION_LINES") || return 1
       964        [[ -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]]
       965    }
       973    select_prompt_target_files() {
       974        local selection_role="${1:-target}"
       975        local selection_label="${2:-$selection_role}"
       976        local selected_line selected_type selected_label target_path
       977        local targets="" raw_selection group_label selected_file_paths=""
       978        local selection_prompt="Select ${selection_label} file or Done:"
       979        local manual_prompt="Enter ${selection_label} file path or choose Done:"
       980
       981        SELECTED_TARGET_FILES=""
       982        if [[ "$selection_role" == "target" ]]; then
       983            SELECTED_TARGET_FILE_PATHS=""
       984            SELECTED_THEORY_SECTIONS_BLOCK=""
       985            SELECTED_THEORY_SECTION_LINES=""
       986        elif [[ "$selection_role" == "source" ]]; then
       987            SELECTED_SOURCE_FILE_PATHS=""
       988        fi
       989
       990        if [[ "$selection_role" == "target" && ( -n "$THEORY_GUIDE_INDEX" || "${SYNC_SELECTION:-0}" == 1 ) ]]; then
       991            # This is one collection session.  Each source's Enter key only
       992            # confirms that source and returns to the chooser; the chooser's
       993            # explicit Done item is the only way to finish the session.
       994            selected_file_paths=""
       995            while true; do
       996                local target_kind source_options
       997                source_options="FILEPATH.md files"
       998                [[ -n "$THEORY_GUIDE_INDEX" ]] && source_options+=$'\n'"$THEORY_GUIDE_INDEX_ACTION"
       999                if [[ -n "$selected_file_paths$SELECTED_THEORY_SECTION_LINES" ]]; then
      1000                    source_options+=$'\nDone'
      1001                fi
      1002                target_kind=$(printf '%s\n' "$source_options" |
      1003                    rofi -dmenu -i -no-custom -p "${SYNC_SELECTION_HEADER:-Select target type:}" -matching normal) || return 1
      1004                case "$target_kind" in
      1005                    "$THEORY_GUIDE_INDEX_ACTION")
      1006                        if select_theory_guide_sections; then
      1007                            :
      1008                        else
      1009                            local selection_status=$?
      1010                            ((selection_status == 2)) || return 1
      1011                        fi
      1012                        ;;
      1013                    "FILEPATH.md files")
      1014                        raw_selection=$(printf '%s\n' "$FILE_MENU_LIST" |
      1015                            rofi -dmenu -i -no-custom -multi-select -group "$selection_label" -p "$selection_prompt" -matching normal) || return 1
      1016                        [[ -n "$raw_selection" ]] || continue
      1017                        while IFS= read -r selected_line; do
      1018                            [[ -n "$selected_line" ]] || continue
      1019                            parse_menu_line "$selected_line" selected_type selected_label target_path
      1020                            case $'\n'"$selected_file_paths"$'\n' in
      1021                                *$'\n'"$target_path"$'\n'*) ;;
      1022                                *)
      1023                                    selected_file_paths+="${selected_file_paths:+$'\n'}$target_path"
      1024                                    SELECTED_TARGET_FILES+="${SELECTED_TARGET_FILES:+ And }$target_path"
      1025                                    ;;
      1026                            esac
      1027                        done <<< "$raw_selection"
      1028                        ;;
      1029                    Done) break ;;
      1030                    *) return 1 ;;
      1031                esac
      1032            done
      1033            [[ -n "$SELECTED_TARGET_FILES$SELECTED_THEORY_SECTIONS_BLOCK" ]] || return 1
      1034            SELECTED_TARGET_FILE_PATHS="$selected_file_paths"
      1035            return 0
      1036        fi
      1037
      1038        group_label="$selection_label (Group ${SELECTION_GROUP_INDEX:-1} of ${SELECTION_GROUP_COUNT:-1})"
      1039
      1040        if [[ -n "$FILE_PATH" ]]; then
      1041            raw_selection=$(printf '%s\n' "$FILE_MENU_LIST" |
      1042                rofi -dmenu -i -no-custom -multi-select -group "$group_label" -p "$selection_prompt" -matching normal) || return 1
      1043            [[ -n "$raw_selection" ]] || return 1
      1044            while IFS= read -r selected_line; do
      1045                [[ -n "$selected_line" ]] || continue
      1046                parse_menu_line "$selected_line" selected_type selected_label target_path
      1047                if [[ -n "$targets" ]]; then targets+=" And $target_path"; else targets="$target_path"; fi
      1048                selected_file_paths+="${selected_file_paths:+$'\n'}$target_path"
      1049            done <<< "$raw_selection"
      1050        else
      1051            while true; do
      1052                target_path=$(printf '%s\n' "Done" |
      1053                    rofi -dmenu -i -p "$manual_prompt" -matching normal) || return 1
      1054                target_path=$(trim_input "$target_path")
      1055                [[ "$target_path" == "Done" ]] && break
      1056                [[ -n "$target_path" ]] || return 1
      1057
      1058                if [[ -n "$targets" ]]; then targets+=" And $target_path"; else targets="$target_path"; fi
      1059                selected_file_paths+="${selected_file_paths:+$'\n'}$target_path"
      1060            done
      1061        fi
      1062
      1063        [[ -n "$targets" ]] || return 1
      1064        SELECTED_TARGET_FILES="$targets"
      1065        if [[ "$selection_role" == "target" ]]; then
      1066            SELECTED_TARGET_FILE_PATHS="$selected_file_paths"
      1067        elif [[ "$selection_role" == "source" ]]; then
      1068            SELECTED_SOURCE_FILE_PATHS="$selected_file_paths"
      1069        fi
      1070        if [[ "$selection_role" == "remove" ]]; then
      1071            printf '%s' "$targets"
      1072        fi
      1073    }
      1074
      1075    select_sync_entities() {
      1076        local SYNC_SELECTION=1 SYNC_SELECTION_HEADER="$1" SYNC_ENTITY_LABEL="${2:-target}"
      1077        local SELECTED_TARGET_FILES="" SELECTED_TARGET_FILE_PATHS=""
      1078        local SELECTED_THEORY_SECTIONS_BLOCK="" SELECTED_THEORY_SECTION_LINES=""
      1079        local FILE_MENU_LIST="" menu_line selected_type selected_label selected_path
      1080
      1081        while IFS= read -r menu_line; do
      1082            [[ -n "$menu_line" ]] || continue
      1083            parse_menu_line "$menu_line" selected_type selected_label selected_path
      1084            case "${selected_path##*/}" in README|README.md) continue ;; esac
      1085            FILE_MENU_LIST+="${FILE_MENU_LIST:+$'\n'}$menu_line"
      1086        done <<< "$SYNC_FILE_MENU_LIST"
      1087
      1088        select_prompt_target_files "target" "$SYNC_ENTITY_LABEL" || return 1
      1089        SYNC_SELECTED_FILES="$SELECTED_TARGET_FILE_PATHS"
      1090        SYNC_SELECTED_SECTIONS="$SELECTED_THEORY_SECTION_LINES"
      1091    }
      1092
      1093    make_sync_entities_block() {
      1094        local heading="$1" files="$2" sections="$3" path selected_line selected_index
      1095        local source source_file anchor
      1096        printf '%s\n' "$heading"
      1097        while IFS= read -r path; do
      1098            [[ -n "$path" ]] && printf '\n- File: `%s`\n' "$path"
      1099        done <<< "$files"
      1100        while IFS= read -r selected_line; do
      1101            [[ -n "$selected_line" ]] || continue
      1102            for selected_index in "${!THEORY_SECTION_MENU[@]}"; do
      1103                if [[ "${THEORY_SECTION_MENU[selected_index]}" == "$selected_line" ]]; then
      1104                    source="${THEORY_SECTION_SOURCES[selected_index]}"
      1105                    source_file="${source%%#*}"
      1106                    anchor="${source#*#}"
      1107                    printf '\n- Heading: `%s`\n  Level: `%s`\n  Source file: `%s`\n' \
      1108                        "${THEORY_SECTION_TITLES[selected_index]}" "${THEORY_SECTION_LEVELS[selected_index]}" "$source_file"
      1109                    if [[ -n "$anchor" && "$anchor" != "$source" ]]; then
      1110                        printf '  Anchor: `%s`\n' "$anchor"
    ✓ • 0ms

## Activity

    $ nl -ba tests/test_picker_ui.py | sed -n '715,925p'; nl -ba tests/test_picker_ui.py | sed -n '1060,1310p'; nl -ba tests/test_picker_gui.py | sed -n '215,290p'
       715            self.assertEqual(picker.MultiSelection(['a']).validation_error(),
       716                             'Select at least 1 file.')
       717
       718
       719    class TheoryTargetFlowTests(unittest.TestCase):
       720        def run_flow(self, with_index, target, with_guide=True, action='7. Markdown'):
       721            script = Path(__file__).resolve().parents[1] / 'prompt_picker' / 'prompt_picker.sh'
       722            with tempfile.TemporaryDirectory(prefix='picker-theory-flow-') as tmp:
       723                root = Path(tmp)
       724                project = root / 'project'
       725                tool = root / 'tool'
       726                bindir = root / 'bin'
       727                project.mkdir()
       728                tool.mkdir()
       729                bindir.mkdir()
       730                (project / 'FILEPATH.md').write_text(
       731                    'CPP | Solver | solver.cpp\nMD | Notes | notes.md\n')
       732                (tool / 'FILEPATH.md').write_text('MD | Other | other.md\n')
       733                if with_index:
       734                    (project / 'Theory_Guide_Sections.md').write_text(
       735                        '| Section Title | Level | Last Updated |\n'
       736                        '| :--- | :---: | :---: |\n'
       737                        '| [Transport](Theory_Guide.md#transport) | H2 | 2026-01-01 |\n'
       738                        '| [Other](Theory_Guide.md#other) | H2 | 2026-01-01 |\n')
       739                if with_guide:
       740                    (project / 'Theory_Guide.md').write_text('## Transport\n\nSection body.\n\n## Other\n\nUnrelated.\n')
       741                shutil.copyfile(script, tool / 'prompt_picker.sh')
       742                shutil.copyfile(script.with_name('picker_ui.py'), tool / 'picker_ui.py')
       743                clipboard = bindir / 'xclip'
       744                clipboard.write_text('#!/bin/sh\ncat >/dev/null\n')
       745                clipboard.chmod(0o755)
       746                server_path = str(root / 'menu.sock')
       747                server = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
       748                server.bind(server_path)
       749                server.listen(1)
       750                server.settimeout(.2)
       751                stop = threading.Event()
       752                requests = []
       753                errors = []
       754                selected_sources = []
       755
       756                def serve():
       757                    while not stop.is_set():
       758                        try:
       759                            connection, _ = server.accept()
       760                        except socket.timeout:
       761                            continue
       762                        except OSError:
       763                            return
       764                        with connection:
       765                            request = json.loads(connection.makefile('rb').readline())
       766                            requests.append(request)
       767                            args = request['arguments']
       768                            title = args[args.index('-p') + 1]
       769                            if title == 'Select project inventory:':
       770                                answer = '0'
       771                            elif title == 'Select File or Action:':
       772                                answer = '1. Prompts'
       773                            elif title == 'Select target type:':
       774                                if target == 'theory':
       775                                    answer = 'Theory Guide Sections' if not selected_sources else 'Done'
       776                                elif target == 'multiple':
       777                                    answer = 'Theory Guide Sections' if not selected_sources else 'Done'
       778                                elif target in ('theory_then_file', 'file_then_theory'):
       779                                    sequence = (['Theory Guide Sections', 'FILEPATH.md files', 'Done']
       780                                                if target == 'theory_then_file' else
       781                                                ['FILEPATH.md files', 'Theory Guide Sections', 'Done'])
       782                                    answer = sequence[len(selected_sources)]
       783                                elif target in ('one_source', 'file'):
       784                                    answer = 'FILEPATH.md files' if not selected_sources else 'Done'
       785                                elif target == 'file_repeat':
       786                                    answer = 'FILEPATH.md files' if len(selected_sources) < 2 else 'Done'
       787                                else:
       788                                    answer = 'FILEPATH.md files'
       789                                if answer in ('Theory Guide Sections', 'FILEPATH.md files'):
       790                                    selected_sources.append(answer)
       791                            elif title == 'Select section(s) or Done:':
       792                                answer = ('\n'.join(request['items']) if target == 'multiple' else
       793                                          '\n'.join(request['items']) if target == 'theory_then_file' else
       794                                          request['items'][0])
       795                            elif title == 'Prompts:':
       796                                if 'Compiler' in action:
       797                                    answer = '8. C++'
       798                                elif 'AGENTS' in action:
       799                                    answer = '2. AGENTS.md'
       800                                else:
       801                                    answer = action
       802                            elif title == 'Markdown:':
       803                                answer = '0'
       804                            elif title == 'C++:':
       805                                answer = '0' if 'Compiler' in action else '1'
       806                            elif title == 'STATE.md:':
       807                                answer = '0'
       808                            elif title == 'AGENTS.md:':
       809                                answer = '0'
       810                            elif title == 'Select target file or Done:':
       811                                answer = ('CPP | Solver | solver.cpp\nMD | Notes | notes.md'
       812                                          if target in ('theory_then_file', 'file_then_theory', 'one_source') else
       813                                          'CPP | Solver | solver.cpp')
       814                            elif title in ('Generate prompt:', 'Prompt action:'):
       815                                answer = 'Generate prompt'
       816                            else:
       817                                errors.append(title)
       818                                answer = ''
       819                            connection.sendall((json.dumps({'value': answer}) + '\n').encode())
       820
       821                thread = threading.Thread(target=serve, daemon=True)
       822                thread.start()
       823                environment = os.environ.copy()
       824                environment.update(PICKER_WORKER='1', PICKER_ACTIVE_WIN='', PICKER_SOCKET=server_path,
       825                                   PICKER_GENERATION='theory-flow', XDG_CONFIG_HOME=str(root / 'config'),
       826                                   PATH=str(bindir) + ':' + environment['PATH'])
       827                try:
       828                    process = subprocess.run(['bash', str(tool / 'prompt_picker.sh')], cwd=project,
       829                                             env=environment, capture_output=True, text=True, timeout=10)
       830                finally:
       831                    stop.set()
       832                    server.close()
       833                    thread.join(timeout=1)
       834                self.assertFalse(errors)
       835                self.assertEqual(process.returncode, 0, process.stderr)
       836                return requests, process.stdout
       837
       838        def test_theory_target_opens_sections_without_file_selection(self):
       839            requests, output = self.run_flow(True, 'theory')
       840            titles = [request['arguments'][request['arguments'].index('-p') + 1] for request in requests]
       841            self.assertEqual(titles, ['Select project inventory:', 'Select File or Action:',
       842                                      'Prompts:', 'Markdown:', 'Select target type:',
       843                                      'Select section(s) or Done:', 'Select target type:',
       844                                      'Prompt action:'])
       845            self.assertNotIn('Theory Guide Sections', requests[1]['items'])
       846            self.assertFalse(any('Transport' in item for item in requests[1]['items']))
       847            source_choice = next(request for request in requests
       848                                 if 'Select target type:' in request['arguments'])
       849            self.assertEqual(source_choice['items'],
       850                             ['FILEPATH.md files', 'Theory Guide Sections', 'Done'])
       851            section_request = next(request for request in requests
       852                                   if 'Select section(s) or Done:' in request['arguments'])
       853            self.assertIn('Transport', section_request['items'][0])
       854            self.assertIn('Theory_Guide.md#transport', output)
       855            self.assertIn('Section body.', output)
       856            self.assertNotIn('Unrelated.', output)
       857            self.assertNotIn('solver.cpp', output)
       858
       859        def test_existing_file_flow_with_and_without_theory_index(self):
       860            for with_index, with_guide in ((False, True), (True, False), (True, True)):
       861                with self.subTest(with_index=with_index, with_guide=with_guide):
       862                    requests, output = self.run_flow(with_index, 'file', with_guide)
       863                    root_items = requests[1]['items']
       864                    self.assertNotIn('Theory Guide Sections', root_items)
       865                    self.assertEqual(any('Select target type:' in request['arguments'] for request in requests),
       866                                     with_index and with_guide)
       867                    file_request = next(request for request in requests
       868                                        if 'Select target file or Done:' in request['arguments'])
       869                    self.assertEqual(file_request['items'], ['CPP | Solver | solver.cpp',
       870                                                            'MD | Notes | notes.md'])
       871                    self.assertIn('solver.cpp', output)
       872                    self.assertNotIn('Selected target section(s)', output)
       873
       874        def test_other_file_prompt_offers_sections(self):
       875            requests, output = self.run_flow(True, 'theory', action='11. Fix Compiler / Syntax Issues')
       876            self.assertTrue(any('Select target type:' in request['arguments'] for request in requests))
       877            self.assertIn('Section body.', output)
       878
       879        def test_multiple_sections_include_both_bodies(self):
       880            requests, output = self.run_flow(True, 'multiple')
       881            self.assertIn('Section body.', output)
       882            self.assertIn('Unrelated.', output)
       883
       884        def test_theory_then_files_returns_to_source_choice_and_keeps_both(self):
       885            requests, output = self.run_flow(True, 'theory_then_file')
       886            titles = [request['arguments'][request['arguments'].index('-p') + 1]
       887                      for request in requests]
       888            self.assertEqual(titles.count('Select target type:'), 3)
       889            self.assertLess(titles.index('Select section(s) or Done:'),
       890                            len(titles) - 2)
       891            self.assertIn('solver.cpp', output)
       892            self.assertIn('notes.md', output)
       893            self.assertIn('Section body.', output)
       894            self.assertIn('Unrelated.', output)
       895
       896        def test_files_then_theory_keeps_both(self):
       897            requests, output = self.run_flow(True, 'file_then_theory')
       898            self.assertIn('solver.cpp', output)
       899            self.assertIn('notes.md', output)
       900            self.assertIn('Section body.', output)
       901
       902        def test_single_source_selection_finishes_only_after_done(self):
       903            requests, output = self.run_flow(True, 'one_source')
       904            titles = [request['arguments'][request['arguments'].index('-p') + 1]
       905                      for request in requests]
       906            self.assertEqual(titles.count('Select target type:'), 2)
       907            self.assertLess(titles.index('Select target file or Done:'),
       908                            titles.index('Prompt action:'))
       909            self.assertIn('solver.cpp', output)
       910
       911        def test_reselecting_a_file_does_not_duplicate_it(self):
       912            requests, output = self.run_flow(True, 'file_repeat')
       913            self.assertEqual(output.count('solver.cpp'), 1)
       914
       915        def test_untargeted_prompt_skips_target_choice(self):
       916            requests, output = self.run_flow(True, 'file', action='Update AGENTS.md')
       917            self.assertFalse(any('Select target type:' in request['arguments'] for request in requests))
       918            self.assertNotIn('Selected target section(s)', output)
       919
       920
       921    class PromptOutputTests(unittest.TestCase):
       922        script = Path(__file__).resolve().parents[1] / 'prompt_picker' / 'prompt_picker.sh'
       923        inventory = ('MD | Readme | README.md\n'
       924                     'PY | Picker UI | prompt_picker/picker_ui.py\n'
       925                     'SH | Picker Script | prompt_picker/prompt_picker.sh\n')
      1060            self.assertIn('STATE.md', output)
      1061            self.assertIn('current status', output)
      1062
      1063        def test_single_file_prompt_contains_selected_path(self):
      1064            output = self.run_prompt('8. Fix Markdown', groups=[['MD | Readme | README.md']])
      1065            self.assertIn('TARGET FILE PATHS: README.md', output)
      1066
      1067        def test_multi_file_one_group_contains_all_selected_paths(self):
      1068            output = self.run_prompt('18. Backup File', groups=[[
      1069                'MD | Readme | README.md', 'PY | Picker UI | prompt_picker/picker_ui.py']])
      1070            self.assertIn('Target file:\nREADME.md', output)
      1071            self.assertIn('Target file:\nprompt_picker/picker_ui.py', output)
      1072
      1073        def test_root_inventory_uses_shared_multi_select_and_commits_multiple_files(self):
      1074            root_files = ['MD | Readme | README.md',
      1075                          'PY | Picker UI | prompt_picker/picker_ui.py']
      1076            output = self.run_prompt('', root_files=root_files)
      1077            self.assertIn('Selected files:', output)
      1078            self.assertIn('README.md', output)
      1079            self.assertIn('prompt_picker/picker_ui.py', output)
      1080
      1081        def test_root_inventory_single_file_commits_without_another_menu(self):
      1082            output = self.run_prompt('', root_files=['MD | Readme | README.md'])
      1083            self.assertIn('Selected files: Readme file in the path: `README.md`.', output)
      1084
      1085        def test_clipboard_failure_still_prints_prompt_and_reports_error(self):
      1086            output = self.run_prompt('Create', with_inventory=False,
      1087                                     clipboard_fails=True, expected_return=1,
      1088                                     expected_error='Could not copy the prompt to the clipboard.')
      1089            self.assertIn('STATE.md', output)
      1090
      1091
      1092    class SyncFlowTests(unittest.TestCase):
      1093        script = Path(__file__).resolve().parents[1] / 'prompt_picker' / 'prompt_picker.sh'
      1094
      1095        @staticmethod
      1096        def menu_title(request):
      1097            args = request['arguments']
      1098            return args[args.index('-p') + 1] if '-p' in args else ''
      1099
      1100        def chooser_requests(self, requests, title):
      1101            return [request for request in requests if self.menu_title(request) == title]
      1102
      1103        def prompt_blocks(self, output):
      1104            target_heading = 'Target Entities — To Be Updated'
      1105            reference_heading = 'Reference Entities — Read-Only'
      1106            self.assertIn(target_heading, output)
      1107            self.assertIn(reference_heading, output)
      1108            self.assertLess(output.index(target_heading), output.index(reference_heading))
      1109            target_block = output.split(target_heading, 1)[1].split(reference_heading, 1)[0]
      1110            reference_block = output.split(reference_heading, 1)[1].split(
      1111                'Synchronization Instructions:', 1)[0]
      1112            return target_block, reference_block
      1113
      1114        def run_sync(self, target_choices, reference_choices, target_files=(),
      1115                     target_sections=(), reference_files=(), reference_sections=()):
      1116            with tempfile.TemporaryDirectory(prefix='picker-sync-test-') as directory:
      1117                root = Path(directory)
      1118                (root / 'FILEPATH.md').write_text(
      1119                    'CPP | First | first.cpp\nCPP | Second | second.cpp\n'
      1120                    'MD | Hidden | nested/README.md\n')
      1121                (root / 'Theory_Guide_Sections.md').write_text(
      1122                    '| Section Title | Level |\n| --- | --- |\n'
      1123                    '| [Alpha](Theory_Guide.md#alpha) | H2 |\n'
      1124                    '| [Beta](Theory_Guide.md#beta) | H3 |\n')
      1125                (root / 'Theory_Guide.md').write_text(
      1126                    '## Alpha\nSECRET SECTION BODY\n\n### Beta\nSECRET NESTED BODY\n')
      1127                (root / 'first.cpp').write_text('SECRET FILE BODY')
      1128                (root / 'second.cpp').write_text('SECOND SECRET BODY')
      1129                shutil.copyfile(self.script, root / 'prompt_picker.sh')
      1130                shutil.copyfile(self.script.with_name('picker_ui.py'), root / 'picker_ui.py')
      1131                bindir = root / 'bin'
      1132                bindir.mkdir()
      1133                clipboard = bindir / 'xclip'
      1134                clipboard.write_text('#!/bin/sh\ncat >/dev/null\n')
      1135                clipboard.chmod(0o755)
      1136                server = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
      1137                socket_path = str(root / 'menu.sock')
      1138                server.bind(socket_path)
      1139                server.listen(1)
      1140                server.settimeout(.2)
      1141                stopped = threading.Event()
      1142                requests = []
      1143                errors = []
      1144                state = {'stage': '', 'target_index': 0, 'reference_index': 0, 'prompts': 0}
      1145
      1146                def choose(items, needles):
      1147                    return '\n'.join(item for item in items
      1148                                     if any(needle in item for needle in needles))
      1149
      1150                def serve():
      1151                    while not stopped.is_set():
      1152                        try:
      1153                            connection, _ = server.accept()
      1154                        except socket.timeout:
      1155                            continue
      1156                        except OSError:
      1157                            return
      1158                        with connection:
      1159                            request = json.loads(connection.makefile('rb').readline())
      1160                            requests.append(request)
      1161                            title = self.menu_title(request)
      1162                            if title == 'Select File or Action:':
      1163                                answer = '1. Prompts'
      1164                            elif title == 'Prompts:':
      1165                                state['prompts'] += 1
      1166                                answer = '10. File Operations' if state['prompts'] == 1 else ''
      1167                            elif title == 'File Operations:':
      1168                                answer = '0'
      1169                            elif title == 'Select Target Entity/Entities (To Be Updated)':
      1170                                state['stage'] = 'target'
      1171                                answer = target_choices[state['target_index']]
      1172                                state['target_index'] += 1
      1173                            elif title == 'Select Reference Entity/Entities (Read-Only)':
      1174                                state['stage'] = 'reference'
      1175                                answer = reference_choices[state['reference_index']]
      1176                                state['reference_index'] += 1
      1177                            elif title == 'Select target file or Done:':
      1178                                answer = choose(request['items'], target_files)
      1179                            elif title == 'Select targets file or Done:':
      1180                                answer = choose(request['items'], target_files)
      1181                            elif title == 'Select reference file or Done:':
      1182                                answer = choose(request['items'], reference_files)
      1183                            elif title == 'Select section(s) or Done:':
      1184                                needles = (target_sections if state['stage'] == 'target'
      1185                                           else reference_sections)
      1186                                answer = choose(request['items'], needles)
      1187                            elif title == 'Prompt action:':
      1188                                answer = 'Generate prompt'
      1189                            else:
      1190                                errors.append(title)
      1191                                answer = ''
      1192                            connection.sendall((json.dumps({'value': answer}) + '\n').encode())
      1193                            if title == 'Prompt action:':
      1194                                return
      1195
      1196                thread = threading.Thread(target=serve, daemon=True)
      1197                thread.start()
      1198                environment = os.environ.copy()
      1199                environment.update(PICKER_WORKER='1', PICKER_ACTIVE_WIN='', PICKER_SOCKET=socket_path,
      1200                                   PICKER_GENERATION='sync-test', XDG_CONFIG_HOME=str(root / 'config'),
      1201                                   PATH=str(bindir) + ':' + environment['PATH'])
      1202                try:
      1203                    process = subprocess.run(['bash', str(root / 'prompt_picker.sh')], cwd=root,
      1204                                             env=environment, capture_output=True, text=True, timeout=10)
      1205                finally:
      1206                    stopped.set()
      1207                    server.close()
      1208                    thread.join(timeout=1)
      1209                self.assertFalse(errors)
      1210                self.assertEqual(process.returncode, 0, process.stderr)
      1211                return requests, process.stdout
      1212
      1213        def test_target_file_then_reference_section(self):
      1214            requests, output = self.run_sync(
      1215                ['FILEPATH.md files', 'Done'],
      1216                ['Theory Guide Sections', 'Done'],
      1217                target_files=['first.cpp'],
      1218                reference_sections=['Alpha'])
      1219            target_block, reference_block = self.prompt_blocks(output)
      1220            self.assertIn('first.cpp', target_block)
      1221            self.assertNotIn('Alpha', target_block)
      1222            self.assertIn('Heading: `Alpha`', reference_block)
      1223            self.assertIn('Level: `H2`', reference_block)
      1224            self.assertIn('Source file: `Theory_Guide.md`', reference_block)
      1225            self.assertIn('Anchor: `alpha`', reference_block)
      1226            self.assertNotIn('first.cpp', reference_block)
      1227            self.assertIn('Update the targets based on the references.', output)
      1228            self.assertIn('Never edit, rewrite, reformat, or otherwise modify any reference entity.',
      1229                          output)
      1230            self.assertNotIn('SECRET', output)
      1231            titles = [self.menu_title(request) for request in requests]
      1232            self.assertLess(titles.index('Select Target Entity/Entities (To Be Updated)'),
      1233                            titles.index('Select Reference Entity/Entities (Read-Only)'))
      1234            target_choosers = self.chooser_requests(
      1235                requests, 'Select Target Entity/Entities (To Be Updated)')
      1236            self.assertNotIn('Done', target_choosers[0]['items'])
      1237            self.assertIn('Done', target_choosers[1]['items'])
      1238            reference_choosers = self.chooser_requests(
      1239                requests, 'Select Reference Entity/Entities (Read-Only)')
      1240            self.assertNotIn('Done', reference_choosers[0]['items'])
      1241            self.assertIn('Done', reference_choosers[1]['items'])
      1242            file_request = self.chooser_requests(requests, 'Select target file or Done:')[0]
      1243            self.assertFalse(any('README' in item for item in file_request['items']))
      1244
      1245        def test_multiple_targets_then_multiple_references(self):
      1246            requests, output = self.run_sync(
      1247                ['FILEPATH.md files', 'Theory Guide Sections', 'Done'],
      1248                ['FILEPATH.md files', 'Theory Guide Sections', 'Done'],
      1249                target_files=['first.cpp', 'second.cpp'],
      1250                target_sections=['Beta'],
      1251                reference_files=['second.cpp'],
      1252                reference_sections=['Alpha'])
      1253            target_block, reference_block = self.prompt_blocks(output)
      1254            for needle in ('first.cpp', 'second.cpp', 'Heading: `Beta`', 'Level: `H3`',
      1255                           'Anchor: `beta`'):
      1256                self.assertIn(needle, target_block)
      1257            self.assertNotIn('Alpha', target_block)
      1258            self.assertIn('second.cpp', reference_block)
      1259            self.assertIn('Heading: `Alpha`', reference_block)
      1260            self.assertIn('Anchor: `alpha`', reference_block)
      1261            self.assertNotIn('Beta', reference_block)
      1262            self.assertNotIn('first.cpp', reference_block)
      1263            self.assertNotIn('SECRET', output)
      1264            self.assertIn('If multiple targets or references are selected, preserve their associations',
      1265                          output)
      1266            self.assertIn('do not modify the overlapping reference content', output)
      1267            reference_file_request = self.chooser_requests(
      1268                requests, 'Select reference file or Done:')[0]
      1269            self.assertFalse(any('README' in item for item in reference_file_request['items']))
      1270
      1271        def test_empty_target_selection_cannot_proceed(self):
      1272            requests, output = self.run_sync([''], ['Theory Guide Sections', 'Done'])
      1273            self.assertEqual(output.strip(), '')
      1274            titles = [self.menu_title(request) for request in requests]
      1275            self.assertNotIn('Prompt action:', titles)
      1276            target_choosers = self.chooser_requests(
      1277                requests, 'Select Target Entity/Entities (To Be Updated)')
      1278            self.assertNotIn('Done', target_choosers[0]['items'])
      1279
      1280        def test_empty_reference_selection_cannot_proceed(self):
      1281            requests, output = self.run_sync(
      1282                ['FILEPATH.md files', 'Done'], [''],
      1283                target_files=['first.cpp'])
      1284            self.assertEqual(output.strip(), '')
      1285            titles = [self.menu_title(request) for request in requests]
      1286            self.assertNotIn('Prompt action:', titles)
      1287            reference_choosers = self.chooser_requests(
      1288                requests, 'Select Reference Entity/Entities (Read-Only)')
      1289            self.assertNotIn('Done', reference_choosers[0]['items'])
      1290
      1291        def test_separate_sync_runs_keep_selections_isolated(self):
      1292            _, first_output = self.run_sync(
      1293                ['FILEPATH.md files', 'Done'], ['Theory Guide Sections', 'Done'],
      1294                target_files=['first.cpp'], reference_sections=['Alpha'])
      1295            _, second_output = self.run_sync(
      1296                ['FILEPATH.md files', 'Done'], ['Theory Guide Sections', 'Done'],
      1297                target_files=['second.cpp'], reference_sections=['Beta'])
      1298            first_target, first_reference = self.prompt_blocks(first_output)
      1299            second_target, second_reference = self.prompt_blocks(second_output)
      1300            self.assertIn('first.cpp', first_target)
      1301            self.assertNotIn('second.cpp', first_target)
      1302            self.assertIn('Alpha', first_reference)
      1303            self.assertNotIn('Beta', first_reference)
      1304            self.assertIn('second.cpp', second_target)
      1305            self.assertNotIn('first.cpp', second_target)
      1306            self.assertIn('Beta', second_reference)
      1307            self.assertNotIn('Alpha', second_reference)
      1308
      1309
      1310    if __name__ == '__main__':
       215            self.type_text('2. Commit Changes')
       216            self.keys('Return')
       217            self.wait_menu('MENU 4 Prompt action:', 1)
       218            self.keys('Return')
       219            output, _ = self.app.communicate(timeout=8)
       220            self.assertIn('Please inspect the current `git status` and `git diff`', output)
       221
       222        def test_multi_file_done_is_keyboard_reachable_and_activatable(self):
       223            self.keys('Left', 'Down', 'Up', 'Right')
       224            self.wait_menu('MENU 1 Select File or Action:', 1)
       225            self.type_text('1. Prompts')
       226            self.keys('Return')
       227            self.wait_menu('MENU 2 Prompts:', 1)
       228            self.type_text('7. Markdown')
       229            self.keys('Return')
       230            self.wait_menu('MENU 3 Markdown:', 1)
       231            self.type_text('Fix')
       232            self.keys('Return')
       233            self.wait_menu('MENU 4 Select target file or Done:', 1)
       234
       235            # Select the last visible row, then use the physical Right Arrow to
       236            # reveal/focus Done. Right alone must not commit the group.
       237            self.keys('Down', 'Return', 'Right')
       238            self.assertIsNone(self.app.poll(), 'Right must not commit the group')
       239            self.keys('Return')
       240            self.wait_menu('MENU 5 Prompt action:', 1)
       241            self.assertIsNone(self.app.poll(), 'group confirmation must not generate the prompt')
       242
       243            # Back restores the selected row and puts keyboard focus on the list.
       244            self.keys('Left')
       245            self.wait_menu('MENU 4 Select target file or Done:', 2)
       246            self.keys('ctrl+Return')
       247            self.wait_menu('MENU 5 Prompt action:', 2)
       248            self.keys('Return')
       249            output, _ = self.app.communicate(timeout=8)
       250            self.assertIn('alpha.py', output)
       251            self.assertNotIn('alpha.md', output)
       252
       253        def test_root_inventory_multi_select_done_is_keyboard_reachable(self):
       254            self.keys('Left', 'Down', 'Up', 'Right')
       255            self.wait_menu('MENU 1 Select File or Action:', 1)
       256
       257            # The Prompts action row precedes inventory rows. Toggle two files, then
       258            # highlight the last selected file so Right reveals and focuses Done.
       259            self.keys('Down', 'Return', 'Down', 'Return', 'Right')
       260            self.assertIsNone(self.app.poll(), 'Right must not commit the root group')
       261            self.keys('Return')
       262            self.wait_menu('MENU 2 Prompt action:', 1)
       263            self.keys('Return')
       264            output, _ = self.app.communicate(timeout=8)
       265            self.assertIn('alpha.md', output)
       266            self.assertIn('alpha.py', output)
       267            self.assertNotIn('Action for target:', self.log_path.read_text())
       268
       269        def test_root_inventory_single_file_done_finishes_without_another_menu(self):
       270            self.keys('Left', 'Down', 'Up', 'Right')
       271            self.wait_menu('MENU 1 Select File or Action:', 1)
       272            self.keys('Down', 'Return', 'Right')
       273            self.assertIsNone(self.app.poll(), 'Right must reveal Done without committing')
       274            self.keys('Return')
       275            self.wait_menu('MENU 2 Prompt action:', 1)
       276            self.keys('Return')
       277            output, _ = self.app.communicate(timeout=8)
       278            self.assertIn('alpha.md', output)
       279            log = self.log_path.read_text()
       280            self.assertNotIn('Action for target:', log)
       281            self.assertNotIn('MENU 3', log)
       282
       283        def test_window_manager_close_cancels_without_output(self):
       284            if not shutil.which('wmctrl'):
       285                self.skipTest('wmctrl is unavailable')
       286            subprocess.run(['wmctrl', '-ic', hex(int(self.win))], check=True)
       287            output, _ = self.app.communicate(timeout=5)
       288            self.assertEqual(output, '')
       289
       290        def test_delete_button_confirms_named_prompt_and_cancel_preserves_it(self):
    ✓ • 0ms

## Activity

    $ rg -n 'file_path\.md|file_path\.txt|LEGACY_TARGET_FILES|Select project inventory|FILEPATH.md|Theory_Guide_Sections' tests prompt_picker/prompt_picker.sh
    prompt_picker/prompt_picker.sh:7:TARGET_FILE="FILEPATH.md"
    prompt_picker/prompt_picker.sh:8:LEGACY_TARGET_FILES=("file_path.md" "file_path" "file_path.txt")
    prompt_picker/prompt_picker.sh:42:    for name in "$TARGET_FILE" "${LEGACY_TARGET_FILES[@]}"; do
    prompt_picker/prompt_picker.sh:95:        done | rofi -dmenu -i -no-custom -format i -p "Select project inventory:" -matching normal
    prompt_picker/prompt_picker.sh:115:FILEPATH_PROMPTS_ACTION="3. FILEPATH.md"
    prompt_picker/prompt_picker.sh:185:Inspect workspace and update `FILEPATH.md` at project root using its embedded schema.
    prompt_picker/prompt_picker.sh:266:Task: Parse `Theory_Guide.md` and generate a clean section index in `Theory_Guide_Sections.md`.
    prompt_picker/prompt_picker.sh:270:To feed section titles directly into an interactive CLI selection menu and prompt templates, I need a minimal, clean Markdown table in `Theory_Guide_Sections.md`.
    prompt_picker/prompt_picker.sh:275:3. Write a clean Markdown table in `Theory_Guide_Sections.md` with only these columns:
    prompt_picker/prompt_picker.sh:281:Output the content directly to `Theory_Guide_Sections.md`.
    prompt_picker/prompt_picker.sh:287:Task: Incrementally synchronize `Theory_Guide_Sections.md` with recent changes in `Theory_Guide.md` using Git diff.
    prompt_picker/prompt_picker.sh:291:`Theory_Guide_Sections.md` is a simple 3-column table: Section Title, Level, Last Updated.
    prompt_picker/prompt_picker.sh:296:   - Before modifying anything, create a backup copy of `Theory_Guide_Sections.md` as `Theory_Guide_Sections.md.bak` in the same directory.
    prompt_picker/prompt_picker.sh:302:2. Apply targeted updates to `Theory_Guide_Sections.md`:
    prompt_picker/prompt_picker.sh:309:3. Save the updated table back to `Theory_Guide_Sections.md`. Ensure Markdown table alignment remains clean.
    prompt_picker/prompt_picker.sh:878:    block+=$'\n\nSection instructions:\n- Treat `Theory_Guide_Sections.md` as an index only. Use each exact heading and anchor above to locate its section in `Theory_Guide.md`; do not read the entire guide just to locate it.\n- Inspect only the selected heading and its contents, ending immediately before the next heading of the same or higher level.\n- Apply the selected prompt only within the selected section range(s); do not modify unselected sections or unrelated files.\n- If selected ranges overlap because both a parent and nested section were chosen, preserve the explicit selection boundaries and apply any overlapping change only once.'
    prompt_picker/prompt_picker.sh:997:            source_options="FILEPATH.md files"
    prompt_picker/prompt_picker.sh:1013:                "FILEPATH.md files")
    prompt_picker/prompt_picker.sh:1236:8. Treat `Theory_Guide_Sections.md` as an index only. Locate each selected section in `Theory_Guide.md` by its exact heading and anchor, and inspect or edit only that heading's range, ending immediately before the next heading of the same or higher level.
    prompt_picker/prompt_picker.sh:1455:            '2. FILEPATH.md:3. FILEPATH.md') PROMPT_DEF_CATEGORY="$FILEPATH_PROMPTS_ACTION" ;;
    prompt_picker/prompt_picker.sh:1515:    case "$targets:$target_source" in Yes:FILEPATH.md|Yes:Theory_Guide_Sections.md|Yes:Both|No:-) ;; *) report_prompt_error "Invalid target settings."; return 1 ;; esac
    prompt_picker/prompt_picker.sh:1516:    case "$references:$reference_source" in Yes:FILEPATH.md|Yes:Theory_Guide_Sections.md|Yes:Both|No:-) ;; *) report_prompt_error "Invalid reference settings."; return 1 ;; esac
    prompt_picker/prompt_picker.sh:1714:        target_source=$(printf '%s\n' FILEPATH.md Theory_Guide_Sections.md Both | rofi -dmenu -i -no-custom -p "Target Source:" -matching normal) || return 0
    prompt_picker/prompt_picker.sh:1715:        case "$target_source" in FILEPATH.md|Theory_Guide_Sections.md|Both) ;; *) return 0 ;; esac
    prompt_picker/prompt_picker.sh:1720:        reference_source=$(printf '%s\n' FILEPATH.md Theory_Guide_Sections.md Both | rofi -dmenu -i -no-custom -p "Reference Source:" -matching normal) || return 0
    prompt_picker/prompt_picker.sh:1721:        case "$reference_source" in FILEPATH.md|Theory_Guide_Sections.md|Both) ;; *) return 0 ;; esac
    prompt_picker/prompt_picker.sh:1752:        [[ "$configured" == FILEPATH.md || "$configured" == Both ]] && [[ -n "$FILE_PATH" ]] && options="FILEPATH.md files"
    prompt_picker/prompt_picker.sh:1753:        if [[ ( "$configured" == Theory_Guide_Sections.md || "$configured" == Both ) && -n "$THEORY_GUIDE_INDEX" ]]; then
    prompt_picker/prompt_picker.sh:1763:            "FILEPATH.md files")
    prompt_picker/prompt_picker.sh:1764:                [[ "$configured" == FILEPATH.md || "$configured" == Both ]] && [[ -n "$FILE_PATH" ]] || return 1
    prompt_picker/prompt_picker.sh:1774:                [[ "$configured" == Theory_Guide_Sections.md || "$configured" == Both ]] && [[ -n "$THEORY_GUIDE_INDEX" ]] || return 1
    prompt_picker/prompt_picker.sh:1801:        block+=$'\n\nTreat `Theory_Guide_Sections.md` as an index only. Locate each selected heading and anchor in `Theory_Guide.md`; restrict inspection or editing to its section range, ending before the next heading of the same or higher level. When parent and nested sections overlap, respect the explicit boundaries and process the overlap only once.'
    prompt_picker/prompt_picker.sh:2007:    chosen_action=$(show_prompt_submenu "FILEPATH.md:" "$LIST_ACTION") || return 0
    prompt_picker/prompt_picker.sh:2201:8. Treat `Theory_Guide_Sections.md` as an index only. Locate each selected section in `Theory_Guide.md` by its exact heading and anchor, and inspect or edit only that heading's range, ending immediately before the next heading of the same or higher level.
    prompt_picker/prompt_picker.sh:2535:    THEORY_GUIDE_INDEX="$(dirname -- "$FILE_PATH")/Theory_Guide_Sections.md"
    tests/test_picker_gui.py:27:            (project / 'FILEPATH.md').write_text(
    tests/test_picker_gui.py:38:            if not (available_root / 'FILEPATH.md').is_file():
    tests/test_picker_gui.py:41:                (available_root / 'FILEPATH.md').write_text(
    tests/test_picker_gui.py:71:        self.wait_menu('MENU 0 Select project inventory:', 1)
    tests/test_picker_gui.py:166:        count = self.menu_count('MENU 0 Select project inventory:')
    tests/test_picker_gui.py:168:        self.wait_menu('MENU 0 Select project inventory:', count + 1)
    tests/test_picker_gui.py:179:        self.wait_menu('MENU 0 Select project inventory:', 2)
    tests/test_picker_ui.py:141:                    '1. Git', '2. AGENTS.md', '3. FILEPATH.md', '4. STATE.md',
    tests/test_picker_ui.py:197:                self.assertEqual(request_data['items'][1:3], ['2. AGENTS.md', '3. FILEPATH.md'])
    tests/test_picker_ui.py:201:                return '3. FILEPATH.md'
    tests/test_picker_ui.py:202:            if title == 'FILEPATH.md:':
    tests/test_picker_ui.py:208:        self.assertIn('FILEPATH.md:', [self.menu_title(item) for item in requests])
    tests/test_picker_ui.py:730:            (project / 'FILEPATH.md').write_text(
    tests/test_picker_ui.py:732:            (tool / 'FILEPATH.md').write_text('MD | Other | other.md\n')
    tests/test_picker_ui.py:734:                (project / 'Theory_Guide_Sections.md').write_text(
    tests/test_picker_ui.py:769:                        if title == 'Select project inventory:':
    tests/test_picker_ui.py:779:                                sequence = (['Theory Guide Sections', 'FILEPATH.md files', 'Done']
    tests/test_picker_ui.py:781:                                            ['FILEPATH.md files', 'Theory Guide Sections', 'Done'])
    tests/test_picker_ui.py:784:                                answer = 'FILEPATH.md files' if not selected_sources else 'Done'
    tests/test_picker_ui.py:786:                                answer = 'FILEPATH.md files' if len(selected_sources) < 2 else 'Done'
    tests/test_picker_ui.py:788:                                answer = 'FILEPATH.md files'
    tests/test_picker_ui.py:789:                            if answer in ('Theory Guide Sections', 'FILEPATH.md files'):
    tests/test_picker_ui.py:841:        self.assertEqual(titles, ['Select project inventory:', 'Select File or Action:',
    tests/test_picker_ui.py:850:                         ['FILEPATH.md files', 'Theory Guide Sections', 'Done'])
    tests/test_picker_ui.py:944:                (root / 'FILEPATH.md').write_text(self.inventory)
    tests/test_picker_ui.py:1000:                            answer = 'FILEPATH.md files' if group_number == 0 else 'Done'
    tests/test_picker_ui.py:1118:            (root / 'FILEPATH.md').write_text(
    tests/test_picker_ui.py:1121:            (root / 'Theory_Guide_Sections.md').write_text(
    tests/test_picker_ui.py:1215:            ['FILEPATH.md files', 'Done'],
    tests/test_picker_ui.py:1247:            ['FILEPATH.md files', 'Theory Guide Sections', 'Done'],
    tests/test_picker_ui.py:1248:            ['FILEPATH.md files', 'Theory Guide Sections', 'Done'],
    tests/test_picker_ui.py:1282:            ['FILEPATH.md files', 'Done'], [''],
    tests/test_picker_ui.py:1293:            ['FILEPATH.md files', 'Done'], ['Theory Guide Sections', 'Done'],
    tests/test_picker_ui.py:1296:            ['FILEPATH.md files', 'Done'], ['Theory Guide Sections', 'Done'],
    ✓ • 0ms

## Activity

    $ nl -ba prompt_picker/picker_ui.py | sed -n '430,525p'; nl -ba prompt_picker/picker_ui.py | sed -n '568,605p'; nl -ba prompt_picker/picker_ui.py | sed -n '822,975p'
       430                        self.close_window()
       431                    else:
       432                        self.reply(conn, menu_reply_value(request, previous['value']))
       433                    return False
       434                self.current = index
       435                self.pending = conn
       436                self.request = request
       437                args = request['arguments']
       438                if '-multiline' in args:
       439                    prompt_index = args.index('-p') + 1 if '-p' in args else len(args)
       440                    if prompt_index >= len(args) or args[prompt_index] != 'Prompt Body:':
       441                        conn.close()
       442                        return False
       443                    return self.receive_prompt_body(conn)
       444                self.title = args[args.index('-p') + 1] if '-p' in args else 'Select:'
       445                if os.environ.get('PICKER_DEBUG'):
       446                    print('MENU', index, self.title, request['items'], file=sys.stderr, flush=True)
       447                self.by_index = '-format' in args and args[args.index('-format') + 1] == 'i'
       448                self.multi = '-multi-select' in args
       449                self.multi_start = (int(args[args.index('-multi-start') + 1])
       450                                    if '-multi-start' in args else 0)
       451                self.group_info = args[args.index('-group') + 1] if '-group' in args else ''
       452                self.final_summary = args[args.index('-summary') + 1] if '-summary' in args else ''
       453                self.custom = '-no-custom' not in args
       454                self.fuzzy = '-matching' in args and args[args.index('-matching') + 1] == 'fuzzy'
       455                self.prompt_edit_records_by_row = {}
       456                self.prompt_edit_records = {}
       457                if '-prompt-edit-records' in args:
       458                    parsed_records = []
       459                    for record_line in args[args.index('-prompt-edit-records') + 1].splitlines():
       460                        record = decode_prompt_edit_record(record_line)
       461                        if (record and record['kind'] in ('custom', 'builtin') and record['id'] and
       462                                0 <= record['row'] < len(request['items'])):
       463                            parsed_records.append(record)
       464                    row_counts = {}
       465                    identity_counts = {}
       466                    for record in parsed_records:
       467                        key = (record['kind'], record['id'])
       468                        row_counts[record['row']] = row_counts.get(record['row'], 0) + 1
       469                        identity_counts[key] = identity_counts.get(key, 0) + 1
       470                    for record in parsed_records:
       471                        key = (record['kind'], record['id'])
       472                        if row_counts[record['row']] == 1 and identity_counts[key] == 1:
       473                            self.prompt_edit_records_by_row[record['row']] = record
       474                            self.prompt_edit_records[key] = record
       475                self.prompt_edit_categories = []
       476                if '-prompt-edit-categories' in args:
       477                    try:
       478                        category_text = base64.b64decode(
       479                            args[args.index('-prompt-edit-categories') + 1].encode('ascii')
       480                        ).decode('utf-8')
       481                        self.prompt_edit_categories = [item for item in category_text.splitlines() if item]
       482                    except (ValueError, UnicodeDecodeError):
       483                        self.prompt_edit_categories = []
       484                self.prompt_action_rows = set()
       485                if '-prompt-actions' in args:
       486                    action_rows = args[args.index('-prompt-actions') + 1].split(',')
       487                    self.prompt_action_rows = {
       488                        int(row) for row in action_rows
       489                        if row.isdigit() and int(row) < len(request['items'])
       490                    } & set(self.prompt_edit_records_by_row)
       491                show_prompt_actions = bool(self.prompt_action_rows)
       492                self.edit_column.set_visible(show_prompt_actions)
       493                self.delete_column.set_visible(show_prompt_actions)
       494                self.prompt_action_press = None
       495                self.label.set_text(self.title)
       496                if self.multi:
       497                    self.resize(900, max(500, self.get_size()[1]))
       498                if self.final_summary:
       499                    self.selection_label.set_text('Selections: ' + self.final_summary)
       500                prior_value = previous['value']
       501                prior_selection = prior_value if isinstance(prior_value, list) else []
       502                self.multi_selection = MultiSelection(request['items'], prior_selection) if self.multi else None
       503                if self.multi:
       504                    self.selection_panel.show_all()
       505                else:
       506                    self.selection_panel.hide()
       507                # The previous stage's TreeView rows belong to a different request.
       508                # Clear them before any filter-change callback can inspect their row
       509                # indices against this request's (possibly much shorter) item list.
       510                self.model.clear()
       511                custom_value = prior_value if self.custom and prior_value not in request['items'] else ''
       512                self.entry.set_text('' if self.multi else (custom_value or ''))
       513                self.populate(prior_value)
       514                self.update_selection_summary()
       515                self.update_buttons()
       516                if self.multi:
       517                    self.view.grab_focus()
       518                    self.multi_done_revealed = False
       519                    self.done_button.hide()
       520                    self.done_action.hide()
       521                else:
       522                    self.entry.grab_focus()
       523                return False
       524
       525            def populate(self, preferred=None):
       568            def selected_value(self):
       569                model, row = self.view.get_selection().get_selected()
       570                if row is not None:
       571                    return str(model[row][1]) if self.by_index else model[row][0]
       572                if self.custom and self.entry.get_text().strip():
       573                    return self.entry.get_text()
       574                return None
       575
       576            def toggle_current(self):
       577                if not self.pending or not self.multi:
       578                    return
       579                model, row = self.view.get_selection().get_selected()
       580                if row is None:
       581                    return
       582                index = int(model[row][1])
       583                if index < self.multi_start:
       584                    self.accept_single()
       585                    return
       586                self.multi_selection.toggle(index)
       587                self.populate(index)
       588                self.update_selection_summary()
       589
       590            def row_activated(self, _view, path, _column):
       591                model_iter = self.model.get_iter(path)
       592                if self.multi and int(self.model[model_iter][1]) >= self.multi_start:
       593                    self.toggle_current()
       594                else:
       595                    self.accept_single() if self.multi else self.accept()
       596
       597            def prompt_action_at(self, x, y):
       598                hit = self.view.get_path_at_pos(int(x), int(y))
       599                if not hit:
       600                    return None
       601                path, column, _cell_x, _cell_y = hit
       602                if column == self.edit_column:
       603                    action = 'Edit'
       604                elif column == self.delete_column:
       605                    action = 'Delete'
       822            def update_selection_summary(self):
       823                if not getattr(self, 'multi', False):
       824                    self.selection_label.set_text(('Selections: ' + self.final_summary)
       825                                                   if self.final_summary else '')
       826                    self.done_button.set_label('Select')
       827                    self.done_button.set_sensitive(True)
       828                    return
       829                values = self.multi_selection.values()
       830                prefix = (self.group_info + ' — ') if self.group_info else ''
       831                error = self.multi_selection.validation_error()
       832                self.selection_label.set_text(
       833                    f'{prefix}Selected: {len(values)} file' + ('s' if len(values) != 1 else '') +
       834                    (f' — {error}' if error else ''))
       835                self.update_selection_panel()
       836                self.done_button.set_label('Done')
       837                # Keep Done focusable even when the count is invalid so Enter can
       838                # produce the validation message without leaving this stage.
       839                self.done_button.set_sensitive(True)
       840
       841            def update_selection_panel(self):
       842                for child in self.selection_list.get_children():
       843                    self.selection_list.remove(child)
       844                values = self.multi_selection.panel_items()
       845                self.selection_empty.set_visible(not values)
       846                for item in values:
       847                    label = Gtk.Label(label=item, xalign=0)
       848                    label.set_line_wrap(True)
       849                    label.set_max_width_chars(28)
       850                    row = Gtk.ListBoxRow()
       851                    row.add(label)
       852                    self.selection_list.add(row)
       853                    row.show_all()
       854
       855            def accept(self):
       856                if not self.pending:
       857                    return
       858                if self.multi:
       859                    error = self.multi_selection.validation_error()
       860                    if error:
       861                        self.selection_label.set_text(self.selection_label.get_text() + ' — ' + error)
       862                        return
       863                    value = self.multi_selection.values()
       864                    self.history.choose(self.current, self.request,
       865                                        sorted(self.multi_selection.selected))
       866                    conn, self.pending = self.pending, None
       867                    self.reply(conn, '\n'.join(value))
       868                    return
       869                value = self.selected_value()
       870                if value is None:
       871                    return
       872                self.history.choose(self.current, self.request, value)
       873                conn, self.pending = self.pending, None
       874                self.reply(conn, value)
       875
       876            def accept_single(self):
       877                """Commit a non-file action row in a mixed multi-select menu."""
       878                if not self.pending:
       879                    return
       880                value = self.selected_value()
       881                if value is None:
       882                    return
       883                self.history.choose(self.current, self.request, value)
       884                conn, self.pending = self.pending, None
       885                self.reply(conn, value)
       886
       887            def back(self):
       888                if self.pending and self.current > 0:
       889                    self.start_worker(self.current - 1)
       890
       891            def forward(self):
       892                if not self.pending or self.title == 'Generate prompt:':
       893                    return
       894                # Moving forward can choose the highlighted item, but final output
       895                # always requires a separate explicit confirmation.
       896                if not self.multi:
       897                    self.accept()
       898
       899            def update_buttons(self):
       900                self.back_button.set_sensitive(self.current > 0)
       901                self.forward_button.set_sensitive(self.current + 1 < len(self.history.steps))
       902
       903            def key_pressed(self, _widget, event):
       904                if (self.multi and self.view.has_focus() and
       905                        event.state & Gdk.ModifierType.CONTROL_MASK and
       906                        event.keyval in (Gdk.KEY_Return, Gdk.KEY_KP_Enter)):
       907                    key = 'Ctrl+Return' if event.keyval == Gdk.KEY_Return else 'Ctrl+KP_Enter'
       908                    action = multi_key_action(
       909                        key, self.view.has_focus(), self.done_button.has_focus())
       910                    if action == 'confirm':
       911                        self.accept()
       912                        return True
       913                if event.state & Gdk.ModifierType.CONTROL_MASK and self.entry.has_focus():
       914                    if event.keyval in (Gdk.KEY_b, Gdk.KEY_f):
       915                        offset = -1 if event.keyval == Gdk.KEY_b else 1
       916                        position = max(0, self.entry.get_position() + offset)
       917                        self.entry.set_position(position)
       918                        return True
       919                if event.state & (Gdk.ModifierType.CONTROL_MASK | Gdk.ModifierType.MOD1_MASK):
       920                    return False
       921                if self.multi and self.done_button.has_focus():
       922                    if event.keyval == Gdk.KEY_Left:
       923                        self.view.grab_focus()
       924                        return True
       925                    if event.keyval == Gdk.KEY_Right:
       926                        return True
       927                if event.keyval == Gdk.KEY_Left:
       928                    self.back(); return True
       929                if event.keyval == Gdk.KEY_Right:
       930                    if self.multi and self.view.has_focus():
       931                        model, row = self.view.get_selection().get_selected()
       932                        position = model.get_path(row).get_indices()[0] if row else None
       933                        highlighted_item = int(model[row][1]) if row else None
       934                        if highlighted_item is not None and highlighted_item >= self.multi_start and multi_right_moves_to_done(
       935                                highlighted_item, self.multi_selection.last_selected):
       936                            self.multi_done_revealed = True
       937                            self.done_button.show()
       938                            self.done_action.show()
       939                            self.main_pane.queue_resize()
       940                            self.queue_resize()
       941                            self.present()
       942                            while Gtk.events_pending():
       943                                Gtk.main_iteration_do(False)
       944                            self.done_button.grab_focus()
       945                            return True
       946                    self.forward(); return True
       947                if event.keyval == Gdk.KEY_Escape:
       948                    self.close_window(); return True
       949                if event.keyval in (Gdk.KEY_Return, Gdk.KEY_KP_Enter):
       950                    if self.multi:
       951                        model, row = self.view.get_selection().get_selected()
       952                        if row is not None and int(model[row][1]) < self.multi_start:
       953                            self.accept_single()
       954                            return True
       955                        action = multi_key_action(
       956                            'Return' if event.keyval == Gdk.KEY_Return else 'KP_Enter',
       957                            self.view.has_focus(), self.done_button.has_focus())
       958                        if action == 'confirm':
       959                            self.accept()
       960                            return True
       961                        if action == 'toggle':
       962                            self.toggle_current()
       963                            return True
       964                        return False
       965                    else:
       966                        self.accept()
       967                    return True
       968                if event.keyval == Gdk.KEY_space and self.multi and self.done_button.has_focus():
       969                    self.accept()
       970                    return True
       971                if event.keyval in (Gdk.KEY_Up, Gdk.KEY_Down):
       972                    model, row = self.view.get_selection().get_selected()
       973                    if len(model):
       974                        index = model.get_path(row).get_indices()[0] if row else 0
       975                        direction = 1 if event.keyval == Gdk.KEY_Down else -1
    ✓ • 0ms

## Activity

    $ sed -n '2347,2398p' prompt_picker/prompt_picker.sh | nl -ba -v2347; sed -n '990,1090p' prompt_picker/prompt_picker.sh | nl -ba -v990
      2347    make_raw_desc() {
      2348        local t="$1"
      2349        local l="$2"
      2350        local p="$3"
      2351        local noun="file"
      2352
      2353        case "$t" in
      2354            CLASS|FUNCTION) noun="files" ;;
      2355        esac
      2356
      2357        printf '%s %s in the path: `%s`' "$l" "$noun" "$p"
      2358    }
      2359
      2360    # Build menu entries from the selected file.
      2361    get_file_menu_list() {
      2362        awk -F'|' '
      2363        BEGIN { OFS = " | " }
      2364
      2365        /^[[:space:]]*#/ { next }
      2366        /^[[:space:]]*-+/ { next }
      2367        /^[[:space:]]*=+/ { next }
      2368        /^[[:space:]]*$/ { next }
      2369
      2370        {
      2371            gsub(/^[[:space:]]+|[[:space:]]+$/, "", $1)
      2372            gsub(/^[[:space:]]+|[[:space:]]+$/, "", $2)
      2373            gsub(/^[[:space:]]+|[[:space:]]+$/, "", $3)
      2374
      2375            if ($1 != "" && $2 != "" && $3 != "") {
      2376                print $1, $2, $3
      2377            } else if ($1 != "") {
      2378                print "<<RAW>>", $0, $0
      2379            }
      2380        }' "$FILE_PATH"
      2381    }
      2382
      2383    trim() {
      2384        local -n value_ref="$1"
      2385        value_ref="${value_ref#"${value_ref%%[![:space:]]*}"}"
      2386        value_ref="${value_ref%"${value_ref##*[![:space:]]}"}"
      2387    }
      2388
      2389    parse_menu_line() {
      2390        local line="$1"
      2391        local -n type_ref="$2"
      2392        local -n label_ref="$3"
      2393        local -n path_ref="$4"
      2394
      2395        IFS='|' read -r type_ref label_ref path_ref <<< "$line"
      2396
      2397        trim "$2"
      2398        trim "$3"
       990        if [[ "$selection_role" == "target" && ( -n "$THEORY_GUIDE_INDEX" || "${SYNC_SELECTION:-0}" == 1 ) ]]; then
       991            # This is one collection session.  Each source's Enter key only
       992            # confirms that source and returns to the chooser; the chooser's
       993            # explicit Done item is the only way to finish the session.
       994            selected_file_paths=""
       995            while true; do
       996                local target_kind source_options
       997                source_options="FILEPATH.md files"
       998                [[ -n "$THEORY_GUIDE_INDEX" ]] && source_options+=$'\n'"$THEORY_GUIDE_INDEX_ACTION"
       999                if [[ -n "$selected_file_paths$SELECTED_THEORY_SECTION_LINES" ]]; then
      1000                    source_options+=$'\nDone'
      1001                fi
      1002                target_kind=$(printf '%s\n' "$source_options" |
      1003                    rofi -dmenu -i -no-custom -p "${SYNC_SELECTION_HEADER:-Select target type:}" -matching normal) || return 1
      1004                case "$target_kind" in
      1005                    "$THEORY_GUIDE_INDEX_ACTION")
      1006                        if select_theory_guide_sections; then
      1007                            :
      1008                        else
      1009                            local selection_status=$?
      1010                            ((selection_status == 2)) || return 1
      1011                        fi
      1012                        ;;
      1013                    "FILEPATH.md files")
      1014                        raw_selection=$(printf '%s\n' "$FILE_MENU_LIST" |
      1015                            rofi -dmenu -i -no-custom -multi-select -group "$selection_label" -p "$selection_prompt" -matching normal) || return 1
      1016                        [[ -n "$raw_selection" ]] || continue
      1017                        while IFS= read -r selected_line; do
      1018                            [[ -n "$selected_line" ]] || continue
      1019                            parse_menu_line "$selected_line" selected_type selected_label target_path
      1020                            case $'\n'"$selected_file_paths"$'\n' in
      1021                                *$'\n'"$target_path"$'\n'*) ;;
      1022                                *)
      1023                                    selected_file_paths+="${selected_file_paths:+$'\n'}$target_path"
      1024                                    SELECTED_TARGET_FILES+="${SELECTED_TARGET_FILES:+ And }$target_path"
      1025                                    ;;
      1026                            esac
      1027                        done <<< "$raw_selection"
      1028                        ;;
      1029                    Done) break ;;
      1030                    *) return 1 ;;
      1031                esac
      1032            done
      1033            [[ -n "$SELECTED_TARGET_FILES$SELECTED_THEORY_SECTIONS_BLOCK" ]] || return 1
      1034            SELECTED_TARGET_FILE_PATHS="$selected_file_paths"
      1035            return 0
      1036        fi
      1037
      1038        group_label="$selection_label (Group ${SELECTION_GROUP_INDEX:-1} of ${SELECTION_GROUP_COUNT:-1})"
      1039
      1040        if [[ -n "$FILE_PATH" ]]; then
      1041            raw_selection=$(printf '%s\n' "$FILE_MENU_LIST" |
      1042                rofi -dmenu -i -no-custom -multi-select -group "$group_label" -p "$selection_prompt" -matching normal) || return 1
      1043            [[ -n "$raw_selection" ]] || return 1
      1044            while IFS= read -r selected_line; do
      1045                [[ -n "$selected_line" ]] || continue
      1046                parse_menu_line "$selected_line" selected_type selected_label target_path
      1047                if [[ -n "$targets" ]]; then targets+=" And $target_path"; else targets="$target_path"; fi
      1048                selected_file_paths+="${selected_file_paths:+$'\n'}$target_path"
      1049            done <<< "$raw_selection"
      1050        else
      1051            while true; do
      1052                target_path=$(printf '%s\n' "Done" |
      1053                    rofi -dmenu -i -p "$manual_prompt" -matching normal) || return 1
      1054                target_path=$(trim_input "$target_path")
      1055                [[ "$target_path" == "Done" ]] && break
      1056                [[ -n "$target_path" ]] || return 1
      1057
      1058                if [[ -n "$targets" ]]; then targets+=" And $target_path"; else targets="$target_path"; fi
      1059                selected_file_paths+="${selected_file_paths:+$'\n'}$target_path"
      1060            done
      1061        fi
      1062
      1063        [[ -n "$targets" ]] || return 1
      1064        SELECTED_TARGET_FILES="$targets"
      1065        if [[ "$selection_role" == "target" ]]; then
      1066            SELECTED_TARGET_FILE_PATHS="$selected_file_paths"
      1067        elif [[ "$selection_role" == "source" ]]; then
      1068            SELECTED_SOURCE_FILE_PATHS="$selected_file_paths"
      1069        fi
      1070        if [[ "$selection_role" == "remove" ]]; then
      1071            printf '%s' "$targets"
      1072        fi
      1073    }
      1074
      1075    select_sync_entities() {
      1076        local SYNC_SELECTION=1 SYNC_SELECTION_HEADER="$1" SYNC_ENTITY_LABEL="${2:-target}"
      1077        local SELECTED_TARGET_FILES="" SELECTED_TARGET_FILE_PATHS=""
      1078        local SELECTED_THEORY_SECTIONS_BLOCK="" SELECTED_THEORY_SECTION_LINES=""
      1079        local FILE_MENU_LIST="" menu_line selected_type selected_label selected_path
      1080
      1081        while IFS= read -r menu_line; do
      1082            [[ -n "$menu_line" ]] || continue
      1083            parse_menu_line "$menu_line" selected_type selected_label selected_path
      1084            case "${selected_path##*/}" in README|README.md) continue ;; esac
      1085            FILE_MENU_LIST+="${FILE_MENU_LIST:+$'\n'}$menu_line"
      1086        done <<< "$SYNC_FILE_MENU_LIST"
      1087
      1088        select_prompt_target_files "target" "$SYNC_ENTITY_LABEL" || return 1
      1089        SYNC_SELECTED_FILES="$SELECTED_TARGET_FILE_PATHS"
      1090        SYNC_SELECTED_SECTIONS="$SELECTED_THEORY_SECTION_LINES"
    ✓ • 0ms

## Activity

    $ nl -ba prompt_picker/prompt_picker.sh | sed -n '1746,1810p'; nl -ba prompt_picker/prompt_picker.sh | sed -n '2528,2578p'; nl -ba prompt_picker/prompt_picker.sh | sed -n '2578,2595p'
      1746    select_custom_entities() {
      1747        local role="$1" configured="$2" options choice raw line type label path status
      1748        local SELECTED_TARGET_FILES="" SELECTED_TARGET_FILE_PATHS="" SELECTED_THEORY_SECTIONS_BLOCK="" SELECTED_THEORY_SECTION_LINES=""
      1749        local files=""
      1750        while true; do
      1751            options=""
      1752            [[ "$configured" == FILEPATH.md || "$configured" == Both ]] && [[ -n "$FILE_PATH" ]] && options="FILEPATH.md files"
      1753            if [[ ( "$configured" == Theory_Guide_Sections.md || "$configured" == Both ) && -n "$THEORY_GUIDE_INDEX" ]]; then
      1754                options+="${options:+$'\n'}$THEORY_GUIDE_INDEX_ACTION"
      1755            fi
      1756            if [[ -z "$options" ]]; then
      1757                report_prompt_error "No configured $role source is available in this project."
      1758                return 1
      1759            fi
      1760            [[ -n "$files$SELECTED_THEORY_SECTION_LINES" ]] && options+=$'\nDone'
      1761            choice=$(printf '%s\n' "$options" | rofi -dmenu -i -no-custom -p "Select $role type:" -matching normal) || return 1
      1762            case "$choice" in
      1763                "FILEPATH.md files")
      1764                    [[ "$configured" == FILEPATH.md || "$configured" == Both ]] && [[ -n "$FILE_PATH" ]] || return 1
      1765                    raw=$(printf '%s\n' "$FILE_MENU_LIST" | rofi -dmenu -i -no-custom -multi-select -group "$role" -p "Select $role file or Done:" -matching normal) || return 1
      1766                    while IFS= read -r line; do
      1767                        [[ -n "$line" ]] || continue
      1768                        parse_menu_line "$line" type label path
      1769                        [[ -n "$path" ]] || continue
      1770                        case $'\n'"$files"$'\n' in *$'\n'"$path"$'\n'*) ;; *) files+="${files:+$'\n'}$path" ;; esac
      1771                    done <<< "$raw"
      1772                    ;;
      1773                "$THEORY_GUIDE_INDEX_ACTION")
      1774                    [[ "$configured" == Theory_Guide_Sections.md || "$configured" == Both ]] && [[ -n "$THEORY_GUIDE_INDEX" ]] || return 1
      1775                    if select_theory_guide_sections; then :; else status=$?; ((status == 2)) || return 1; fi
      1776                    ;;
      1777                Done) [[ -n "$files$SELECTED_THEORY_SECTION_LINES" ]] || continue; break ;;
      1778                *) return 1 ;;
      1779            esac
      1780        done
      1781        CUSTOM_SELECTED_FILES="$files"
      1782        CUSTOM_SELECTED_SECTIONS="$SELECTED_THEORY_SECTION_LINES"
      1783    }
      1784
      1785    run_prompt_with_settings() {
      1786        local category="$1" name="$2" targets="$3" target_source="$4"
      1787        local references="$5" reference_source="$6" body="$7" block=""
      1788        local target_files="" target_sections="" reference_files="" reference_sections=""
      1789        if [[ "$targets" == Yes ]]; then
      1790            select_custom_entities targets "$target_source" || return 0
      1791            target_files="$CUSTOM_SELECTED_FILES"; target_sections="$CUSTOM_SELECTED_SECTIONS"
      1792            block=$(make_sync_entities_block "Editable targets (process according to the prompt body):" "$target_files" "$target_sections")
      1793        fi
      1794        if [[ "$references" == Yes ]]; then
      1795            select_custom_entities references "$reference_source" || return 0
      1796            reference_files="$CUSTOM_SELECTED_FILES"; reference_sections="$CUSTOM_SELECTED_SECTIONS"
      1797            [[ -n "$block" ]] && block+=$'\n\n'
      1798            block+="$(make_sync_entities_block "Read-only references (do not modify):" "$reference_files" "$reference_sections")"
      1799        fi
      1800        if [[ -n "$target_sections$reference_sections" ]]; then
      1801            block+=$'\n\nTreat `Theory_Guide_Sections.md` as an index only. Locate each selected heading and anchor in `Theory_Guide.md`; restrict inspection or editing to its section range, ending before the next heading of the same or higher level. When parent and nested sections overlap, respect the explicit boundaries and process the overlap only once.'
      1802        fi
      1803        [[ -n "$block" ]] && body+=$'\n\n'"$block"
      1804        local SELECTION_SUMMARY=""
      1805        copy_and_paste_prompt "$body" 1 0
      1806    }
      1807
      1808    run_saved_prompt() {
      1809        local selected_id="$1" id category64 name64 targets target_source references reference_source body64 body index selected=-1
      1810        load_custom_prompts || return 0
      2528            "$MAIN_PROJECT_PROMPTS_ACTION") show_main_project_prompts_menu || exit 1 ;;
      2529            *) exit 0 ;;
      2530        esac
      2531        [[ "$PIPELINE_SELECTED" -eq 1 ]] || exit 0
      2532    fi
      2533
      2534    if [[ -n "$FILE_PATH" ]]; then
      2535        THEORY_GUIDE_INDEX="$(dirname -- "$FILE_PATH")/Theory_Guide_Sections.md"
      2536        [[ -f "$THEORY_GUIDE_INDEX" && -f "$(dirname -- "$FILE_PATH")/Theory_Guide.md" ]] || THEORY_GUIDE_INDEX=""
      2537    fi
      2538
      2539    # Normalize the file list once and reuse the same snapshot in every menu.
      2540    # A new invocation reloads the list after project-list updates.
      2541    if [[ -n "$FILE_PATH" ]]; then
      2542        FILE_MENU_LIST=$(get_file_menu_list)
      2543    else
      2544        FILE_MENU_LIST=""
      2545    fi
      2546    select_root_files() {
      2547        local -a items=()
      2548        items+=("$MAIN_PROJECT_PROMPTS_ACTION")
      2549        while IFS= read -r line; do
      2550            [[ -n "$line" ]] && items+=("$line")
      2551        done <<< "$FILE_MENU_LIST"
      2552
      2553        printf '%s\n' "${items[@]}" |
      2554            rofi -dmenu -i -no-custom -multi-select -multi-start 1 \
      2555                -group "root files" -p "Select File or Action:" -matching normal
      2556    }
      2557
      2558    # The initial mixed menu uses the shared multi-selection controller for file
      2559    # rows while Prompts remains an ordinary single-choice row.
      2560    SELECTED_LINES=$(select_root_files) || exit 0
      2561    [[ -n "$SELECTED_LINES" ]] || exit 0
      2562    if [[ "$SELECTED_LINES" == "$MAIN_PROJECT_PROMPTS_ACTION" ]]; then
      2563        show_main_project_prompts_menu || exit 1
      2564        [[ "$PIPELINE_SELECTED" -eq 1 ]] || exit 0
      2565    else
      2566        while IFS= read -r SELECTED_LINE; do
      2567            [[ -n "$SELECTED_LINE" ]] || continue
      2568            CURRENT_DESC=$(describe_menu_line "$SELECTED_LINE")
      2569            if [[ -n "$TARGET_DESC" ]]; then TARGET_DESC+=" And $CURRENT_DESC"; else TARGET_DESC="$CURRENT_DESC"; fi
      2570            ((SELECTED_COUNT += 1))
      2571        done <<< "$SELECTED_LINES"
      2572        FINAL_PROMPT="Selected files: $TARGET_DESC."
      2573        copy_and_paste_prompt "$FINAL_PROMPT" 0 || exit 1
      2574        exit 0
      2575    fi
      2576
      2577    FINAL_PROMPT=""
      2578
      2578
      2579    case "$CHOSEN_ACTION" in
      2580        *"ApexFVM: The 5-Stage C++ Performance Pipeline for Project"*)
      2581            APEXFVM_STAGES=(
      2582                "Stage 1: Heap Memory Audit & Pre-allocation"
      2583                "Stage 2: Reference Pass & Move Semantics Optimization"
      2584                "Stage 3: Compile-Time Optimizations (constexpr & Inline)"
      2585                "Stage 4: Compiler & CMake Optimization Flags"
      2586                "Stage 5: Cache Locality & Data Layout Optimization"
      2587            )
      2588
      2589            CHOSEN_STAGE=$(
      2590                printf '%s\n' "${APEXFVM_STAGES[@]}" |
      2591                    rofi -dmenu -i -no-custom -p "ApexFVM Stage for target:" -matching fuzzy
      2592            )
      2593
      2594            [[ -n "$CHOSEN_STAGE" ]] || exit 0
      2595
    ✓ • 0ms

## Activity

    $ nl -ba prompt_picker/prompt_picker.sh | sed -n '2389,2415p'; nl -ba prompt_picker/prompt_picker.sh | sed -n '1610,1655p'; nl -ba prompt_picker/prompt_picker.sh | sed -n '2190,2235p'; nl -ba tests/test_picker_ui.py | sed -n '830,915p'; nl -ba tests/test_picker_ui.py | sed -n '1213,1290p'
      2389    parse_menu_line() {
      2390        local line="$1"
      2391        local -n type_ref="$2"
      2392        local -n label_ref="$3"
      2393        local -n path_ref="$4"
      2394
      2395        IFS='|' read -r type_ref label_ref path_ref <<< "$line"
      2396
      2397        trim "$2"
      2398        trim "$3"
      2399        trim "$4"
      2400    }
      2401
      2402    describe_menu_line() {
      2403        local line="$1"
      2404        local type label path
      2405
      2406        parse_menu_line "$line" type label path
      2407
      2408        if [[ "$type" == "<<RAW>>" ]]; then
      2409            printf '%s' "$path"
      2410        else
      2411            make_raw_desc "$type" "$label" "$path"
      2412        fi
      2413    }
      2414
      2415    show_remove_prompt() {
      1610
      1611    list_prompt_categories() {
      1612        load_builtin_prompt_overrides || return 1
      1613        load_builtin_prompt_hidden || return 1
      1614        PROMPT_CATEGORIES=()
      1615        local category existing found prompt_id
      1616        local -a standard_categories=("$GIT_PROMPTS_ACTION" "$AGENTS_PROMPTS_ACTION" "$FILEPATH_PROMPTS_ACTION" \
      1617            "$STATE_PROMPTS_ACTION" "$AGENT_REPORT_PROMPTS_ACTION" "$TASK_PLAN_PROMPTS_ACTION" \
      1618            "$MARKDOWN_PROMPTS_ACTION" "$CPP_PROMPTS_ACTION" "$CFD_PROMPTS_ACTION" \
      1619            "$FILE_OPERATIONS_PROMPTS_ACTION" "$THEORY_GUIDE_PROMPTS_ACTION")
      1620        local -a active_builtin_categories=()
      1621        while IFS= read -r prompt_id; do
      1622            builtin_prompt_is_hidden "$prompt_id" && continue
      1623            builtin_prompt_definition "$prompt_id" || continue
      1624            apply_builtin_prompt_override "$prompt_id" || continue
      1625            category="$PROMPT_DEF_CATEGORY"
      1626            found=0
      1627            for existing in "${active_builtin_categories[@]}"; do [[ "$category" == "$existing" ]] && found=1 && break; done
      1628            ((found)) || active_builtin_categories+=("$category")
      1629        done < <(builtin_prompt_ids)
      1630
      1631        for category in "${standard_categories[@]}"; do
      1632            for existing in "${active_builtin_categories[@]}"; do
      1633                if [[ "$category" == "$existing" ]]; then
      1634                    PROMPT_CATEGORIES+=("$category")
      1635                    break
      1636                fi
      1637            done
      1638        done
      1639        for category in "${CUSTOM_CATEGORIES[@]}"; do
      1640            found=0
      1641            for existing in "${PROMPT_CATEGORIES[@]}"; do [[ "$category" == "$existing" ]] && found=1 && break; done
      1642            ((found)) || PROMPT_CATEGORIES+=("$category")
      1643        done
      1644        for category in "${active_builtin_categories[@]}"; do
      1645            found=0
      1646            for existing in "${PROMPT_CATEGORIES[@]}"; do [[ "$category" == "$existing" ]] && found=1 && break; done
      1647            ((found)) || PROMPT_CATEGORIES+=("$category")
      1648        done
      1649    }
      1650
      1651    restore_hidden_prompt_menu() {
      1652        local id selected effective_name effective_category
      1653        local -a hidden_ids=() entries=()
      1654        load_builtin_prompt_hidden || return 1
      1655        ((${#BUILTIN_HIDDEN_IDS[@]})) || return 0
      2190                sync_prompt=$(make_sync_entities_block 'Target Entities — To Be Updated' "$target_files" "$target_sections")
      2191                sync_prompt+=$'\n\n'"$(make_sync_entities_block 'Reference Entities — Read-Only' "$reference_files" "$reference_sections")"
      2192                sync_prompt+=$'\n\n'$(cat <<'PROMPT'
      2193    Synchronization Instructions:
      2194    1. Treat all Reference Entities as read-only and authoritative for this synchronization task.
      2195    2. Compare the relevant information in the references with the selected Target Entities.
      2196    3. Update the targets based on the references. Modify only the selected Target Entities to bring them into alignment with the references.
      2197    4. Never edit, rewrite, reformat, or otherwise modify any reference entity.
      2198    5. If a target overlaps any reference entity, do not modify the overlapping reference content; ask for clarification if the requested synchronization requires changing it.
      2199    6. For target files, edit the selected files directly.
      2200    7. For target sections, edit only the selected section ranges in `Theory_Guide.md`; do not modify unrelated sections.
      2201    8. Treat `Theory_Guide_Sections.md` as an index only. Locate each selected section in `Theory_Guide.md` by its exact heading and anchor, and inspect or edit only that heading's range, ending immediately before the next heading of the same or higher level.
      2202    9. If multiple targets or references are selected, preserve their associations and avoid applying unrelated reference information to a target.
      2203    10. Preserve existing project conventions, formatting, and LaTeX notation standards where applicable.
      2204    11. Do not inspect, read, edit, or update any file named README or README.md.
      2205    12. Do not embed full file contents or section bodies in this prompt.
      2206    PROMPT
      2207    )
      2208                copy_and_paste_prompt "$sync_prompt" 1 0
      2209                ;;
      2210            "$BACKUP_FILE_ACTION")
      2211                select_prompt_target_files || return 0
      2212                file_path="$SELECTED_TARGET_FILES"
      2213                SELECTION_SUMMARY=$(make_target_selection_summary "target (Group 1 of 1)")
      2214                local backup_prompt
      2215                backup_prompt=$(make_backup_file_prompt "$SELECTED_TARGET_FILE_PATHS")
      2216                if [[ -z "$SELECTED_TARGET_FILE_PATHS" && -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]]; then
      2217                    backup_prompt='Create an exact, byte-for-byte backup of `Theory_Guide.md` as `Theory_Guide.md.bak` in the same directory. Do not edit the guide or any other file. Confirm the backup path and success.'
      2218                elif [[ -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]] && ! selected_theory_guide_file_is_targeted; then
      2219                    backup_prompt+=$'\n\nAlso create one exact, byte-for-byte backup of `Theory_Guide.md` as `Theory_Guide.md.bak` for the selected section ranges. Do not edit the guide or any other file.'
      2220                fi
      2221                copy_and_paste_prompt "$backup_prompt"
      2222                ;;
      2223            "$RESTORE_FILE_ACTION")
      2224                select_prompt_target_files || return 0
      2225                file_path="$SELECTED_TARGET_FILES"
      2226                SELECTION_SUMMARY=$(make_target_selection_summary "target (Group 1 of 1)")
      2227                local restore_prompt
      2228                restore_prompt=$(make_restore_file_prompt "$SELECTED_TARGET_FILE_PATHS")
      2229                if [[ -z "$SELECTED_TARGET_FILE_PATHS" && -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]]; then
      2230                    restore_prompt='Restore only the selected Theory Guide section range(s) in `Theory_Guide.md` from `Theory_Guide.md.bak`. Locate each section by its exact heading and anchor, inspect only that selected range in the guide and backup, and replace only that range. Preserve every unselected section and do not modify another file. If selected ranges overlap, restore the overlapping content only once.'
      2231                elif [[ -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]] && ! selected_theory_guide_file_is_targeted; then
      2232                    restore_prompt+=$'\n\nFor selected section ranges whose source file is not also listed as a complete target file, restore only those ranges from `Theory_Guide.md.bak`, preserving all unselected sections. If a source file is already a complete target file, its complete-file restore covers its selected sections; do not restore those ranges a second time.'
      2233                fi
      2234                copy_and_paste_prompt "$restore_prompt"
      2235                ;;
       830                finally:
       831                    stop.set()
       832                    server.close()
       833                    thread.join(timeout=1)
       834                self.assertFalse(errors)
       835                self.assertEqual(process.returncode, 0, process.stderr)
       836                return requests, process.stdout
       837
       838        def test_theory_target_opens_sections_without_file_selection(self):
       839            requests, output = self.run_flow(True, 'theory')
       840            titles = [request['arguments'][request['arguments'].index('-p') + 1] for request in requests]
       841            self.assertEqual(titles, ['Select project inventory:', 'Select File or Action:',
       842                                      'Prompts:', 'Markdown:', 'Select target type:',
       843                                      'Select section(s) or Done:', 'Select target type:',
       844                                      'Prompt action:'])
       845            self.assertNotIn('Theory Guide Sections', requests[1]['items'])
       846            self.assertFalse(any('Transport' in item for item in requests[1]['items']))
       847            source_choice = next(request for request in requests
       848                                 if 'Select target type:' in request['arguments'])
       849            self.assertEqual(source_choice['items'],
       850                             ['FILEPATH.md files', 'Theory Guide Sections', 'Done'])
       851            section_request = next(request for request in requests
       852                                   if 'Select section(s) or Done:' in request['arguments'])
       853            self.assertIn('Transport', section_request['items'][0])
       854            self.assertIn('Theory_Guide.md#transport', output)
       855            self.assertIn('Section body.', output)
       856            self.assertNotIn('Unrelated.', output)
       857            self.assertNotIn('solver.cpp', output)
       858
       859        def test_existing_file_flow_with_and_without_theory_index(self):
       860            for with_index, with_guide in ((False, True), (True, False), (True, True)):
       861                with self.subTest(with_index=with_index, with_guide=with_guide):
       862                    requests, output = self.run_flow(with_index, 'file', with_guide)
       863                    root_items = requests[1]['items']
       864                    self.assertNotIn('Theory Guide Sections', root_items)
       865                    self.assertEqual(any('Select target type:' in request['arguments'] for request in requests),
       866                                     with_index and with_guide)
       867                    file_request = next(request for request in requests
       868                                        if 'Select target file or Done:' in request['arguments'])
       869                    self.assertEqual(file_request['items'], ['CPP | Solver | solver.cpp',
       870                                                            'MD | Notes | notes.md'])
       871                    self.assertIn('solver.cpp', output)
       872                    self.assertNotIn('Selected target section(s)', output)
       873
       874        def test_other_file_prompt_offers_sections(self):
       875            requests, output = self.run_flow(True, 'theory', action='11. Fix Compiler / Syntax Issues')
       876            self.assertTrue(any('Select target type:' in request['arguments'] for request in requests))
       877            self.assertIn('Section body.', output)
       878
       879        def test_multiple_sections_include_both_bodies(self):
       880            requests, output = self.run_flow(True, 'multiple')
       881            self.assertIn('Section body.', output)
       882            self.assertIn('Unrelated.', output)
       883
       884        def test_theory_then_files_returns_to_source_choice_and_keeps_both(self):
       885            requests, output = self.run_flow(True, 'theory_then_file')
       886            titles = [request['arguments'][request['arguments'].index('-p') + 1]
       887                      for request in requests]
       888            self.assertEqual(titles.count('Select target type:'), 3)
       889            self.assertLess(titles.index('Select section(s) or Done:'),
       890                            len(titles) - 2)
       891            self.assertIn('solver.cpp', output)
       892            self.assertIn('notes.md', output)
       893            self.assertIn('Section body.', output)
       894            self.assertIn('Unrelated.', output)
       895
       896        def test_files_then_theory_keeps_both(self):
       897            requests, output = self.run_flow(True, 'file_then_theory')
       898            self.assertIn('solver.cpp', output)
       899            self.assertIn('notes.md', output)
       900            self.assertIn('Section body.', output)
       901
       902        def test_single_source_selection_finishes_only_after_done(self):
       903            requests, output = self.run_flow(True, 'one_source')
       904            titles = [request['arguments'][request['arguments'].index('-p') + 1]
       905                      for request in requests]
       906            self.assertEqual(titles.count('Select target type:'), 2)
       907            self.assertLess(titles.index('Select target file or Done:'),
       908                            titles.index('Prompt action:'))
       909            self.assertIn('solver.cpp', output)
       910
       911        def test_reselecting_a_file_does_not_duplicate_it(self):
       912            requests, output = self.run_flow(True, 'file_repeat')
       913            self.assertEqual(output.count('solver.cpp'), 1)
       914
       915        def test_untargeted_prompt_skips_target_choice(self):
      1213        def test_target_file_then_reference_section(self):
      1214            requests, output = self.run_sync(
      1215                ['FILEPATH.md files', 'Done'],
      1216                ['Theory Guide Sections', 'Done'],
      1217                target_files=['first.cpp'],
      1218                reference_sections=['Alpha'])
      1219            target_block, reference_block = self.prompt_blocks(output)
      1220            self.assertIn('first.cpp', target_block)
      1221            self.assertNotIn('Alpha', target_block)
      1222            self.assertIn('Heading: `Alpha`', reference_block)
      1223            self.assertIn('Level: `H2`', reference_block)
      1224            self.assertIn('Source file: `Theory_Guide.md`', reference_block)
      1225            self.assertIn('Anchor: `alpha`', reference_block)
      1226            self.assertNotIn('first.cpp', reference_block)
      1227            self.assertIn('Update the targets based on the references.', output)
      1228            self.assertIn('Never edit, rewrite, reformat, or otherwise modify any reference entity.',
      1229                          output)
      1230            self.assertNotIn('SECRET', output)
      1231            titles = [self.menu_title(request) for request in requests]
      1232            self.assertLess(titles.index('Select Target Entity/Entities (To Be Updated)'),
      1233                            titles.index('Select Reference Entity/Entities (Read-Only)'))
      1234            target_choosers = self.chooser_requests(
      1235                requests, 'Select Target Entity/Entities (To Be Updated)')
      1236            self.assertNotIn('Done', target_choosers[0]['items'])
      1237            self.assertIn('Done', target_choosers[1]['items'])
      1238            reference_choosers = self.chooser_requests(
      1239                requests, 'Select Reference Entity/Entities (Read-Only)')
      1240            self.assertNotIn('Done', reference_choosers[0]['items'])
      1241            self.assertIn('Done', reference_choosers[1]['items'])
      1242            file_request = self.chooser_requests(requests, 'Select target file or Done:')[0]
      1243            self.assertFalse(any('README' in item for item in file_request['items']))
      1244
      1245        def test_multiple_targets_then_multiple_references(self):
      1246            requests, output = self.run_sync(
      1247                ['FILEPATH.md files', 'Theory Guide Sections', 'Done'],
      1248                ['FILEPATH.md files', 'Theory Guide Sections', 'Done'],
      1249                target_files=['first.cpp', 'second.cpp'],
      1250                target_sections=['Beta'],
      1251                reference_files=['second.cpp'],
      1252                reference_sections=['Alpha'])
      1253            target_block, reference_block = self.prompt_blocks(output)
      1254            for needle in ('first.cpp', 'second.cpp', 'Heading: `Beta`', 'Level: `H3`',
      1255                           'Anchor: `beta`'):
      1256                self.assertIn(needle, target_block)
      1257            self.assertNotIn('Alpha', target_block)
      1258            self.assertIn('second.cpp', reference_block)
      1259            self.assertIn('Heading: `Alpha`', reference_block)
      1260            self.assertIn('Anchor: `alpha`', reference_block)
      1261            self.assertNotIn('Beta', reference_block)
      1262            self.assertNotIn('first.cpp', reference_block)
      1263            self.assertNotIn('SECRET', output)
      1264            self.assertIn('If multiple targets or references are selected, preserve their associations',
      1265                          output)
      1266            self.assertIn('do not modify the overlapping reference content', output)
      1267            reference_file_request = self.chooser_requests(
      1268                requests, 'Select reference file or Done:')[0]
      1269            self.assertFalse(any('README' in item for item in reference_file_request['items']))
      1270
      1271        def test_empty_target_selection_cannot_proceed(self):
      1272            requests, output = self.run_sync([''], ['Theory Guide Sections', 'Done'])
      1273            self.assertEqual(output.strip(), '')
      1274            titles = [self.menu_title(request) for request in requests]
      1275            self.assertNotIn('Prompt action:', titles)
      1276            target_choosers = self.chooser_requests(
      1277                requests, 'Select Target Entity/Entities (To Be Updated)')
      1278            self.assertNotIn('Done', target_choosers[0]['items'])
      1279
      1280        def test_empty_reference_selection_cannot_proceed(self):
      1281            requests, output = self.run_sync(
      1282                ['FILEPATH.md files', 'Done'], [''],
      1283                target_files=['first.cpp'])
      1284            self.assertEqual(output.strip(), '')
      1285            titles = [self.menu_title(request) for request in requests]
      1286            self.assertNotIn('Prompt action:', titles)
      1287            reference_choosers = self.chooser_requests(
      1288                requests, 'Select Reference Entity/Entities (Read-Only)')
      1289            self.assertNotIn('Done', reference_choosers[0]['items'])
      1290
    ✓ • 0ms

## Activity

    $ sed -n '715,840p' tests/test_picker_ui.py | nl -ba -v715; rg -n 'Section body|Unrelated\.|SECRET' prompt_picker/prompt_picker.sh tests/test_picker_ui.py
       715            self.assertEqual(picker.MultiSelection(['a']).validation_error(),
       716                             'Select at least 1 file.')
       717
       718
       719    class TheoryTargetFlowTests(unittest.TestCase):
       720        def run_flow(self, with_index, target, with_guide=True, action='7. Markdown'):
       721            script = Path(__file__).resolve().parents[1] / 'prompt_picker' / 'prompt_picker.sh'
       722            with tempfile.TemporaryDirectory(prefix='picker-theory-flow-') as tmp:
       723                root = Path(tmp)
       724                project = root / 'project'
       725                tool = root / 'tool'
       726                bindir = root / 'bin'
       727                project.mkdir()
       728                tool.mkdir()
       729                bindir.mkdir()
       730                (project / 'FILEPATH.md').write_text(
       731                    'CPP | Solver | solver.cpp\nMD | Notes | notes.md\n')
       732                (tool / 'FILEPATH.md').write_text('MD | Other | other.md\n')
       733                if with_index:
       734                    (project / 'Theory_Guide_Sections.md').write_text(
       735                        '| Section Title | Level | Last Updated |\n'
       736                        '| :--- | :---: | :---: |\n'
       737                        '| [Transport](Theory_Guide.md#transport) | H2 | 2026-01-01 |\n'
       738                        '| [Other](Theory_Guide.md#other) | H2 | 2026-01-01 |\n')
       739                if with_guide:
       740                    (project / 'Theory_Guide.md').write_text('## Transport\n\nSection body.\n\n## Other\n\nUnrelated.\n')
       741                shutil.copyfile(script, tool / 'prompt_picker.sh')
       742                shutil.copyfile(script.with_name('picker_ui.py'), tool / 'picker_ui.py')
       743                clipboard = bindir / 'xclip'
       744                clipboard.write_text('#!/bin/sh\ncat >/dev/null\n')
       745                clipboard.chmod(0o755)
       746                server_path = str(root / 'menu.sock')
       747                server = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
       748                server.bind(server_path)
       749                server.listen(1)
       750                server.settimeout(.2)
       751                stop = threading.Event()
       752                requests = []
       753                errors = []
       754                selected_sources = []
       755
       756                def serve():
       757                    while not stop.is_set():
       758                        try:
       759                            connection, _ = server.accept()
       760                        except socket.timeout:
       761                            continue
       762                        except OSError:
       763                            return
       764                        with connection:
       765                            request = json.loads(connection.makefile('rb').readline())
       766                            requests.append(request)
       767                            args = request['arguments']
       768                            title = args[args.index('-p') + 1]
       769                            if title == 'Select project inventory:':
       770                                answer = '0'
       771                            elif title == 'Select File or Action:':
       772                                answer = '1. Prompts'
       773                            elif title == 'Select target type:':
       774                                if target == 'theory':
       775                                    answer = 'Theory Guide Sections' if not selected_sources else 'Done'
       776                                elif target == 'multiple':
       777                                    answer = 'Theory Guide Sections' if not selected_sources else 'Done'
       778                                elif target in ('theory_then_file', 'file_then_theory'):
       779                                    sequence = (['Theory Guide Sections', 'FILEPATH.md files', 'Done']
       780                                                if target == 'theory_then_file' else
       781                                                ['FILEPATH.md files', 'Theory Guide Sections', 'Done'])
       782                                    answer = sequence[len(selected_sources)]
       783                                elif target in ('one_source', 'file'):
       784                                    answer = 'FILEPATH.md files' if not selected_sources else 'Done'
       785                                elif target == 'file_repeat':
       786                                    answer = 'FILEPATH.md files' if len(selected_sources) < 2 else 'Done'
       787                                else:
       788                                    answer = 'FILEPATH.md files'
       789                                if answer in ('Theory Guide Sections', 'FILEPATH.md files'):
       790                                    selected_sources.append(answer)
       791                            elif title == 'Select section(s) or Done:':
       792                                answer = ('\n'.join(request['items']) if target == 'multiple' else
       793                                          '\n'.join(request['items']) if target == 'theory_then_file' else
       794                                          request['items'][0])
       795                            elif title == 'Prompts:':
       796                                if 'Compiler' in action:
       797                                    answer = '8. C++'
       798                                elif 'AGENTS' in action:
       799                                    answer = '2. AGENTS.md'
       800                                else:
       801                                    answer = action
       802                            elif title == 'Markdown:':
       803                                answer = '0'
       804                            elif title == 'C++:':
       805                                answer = '0' if 'Compiler' in action else '1'
       806                            elif title == 'STATE.md:':
       807                                answer = '0'
       808                            elif title == 'AGENTS.md:':
       809                                answer = '0'
       810                            elif title == 'Select target file or Done:':
       811                                answer = ('CPP | Solver | solver.cpp\nMD | Notes | notes.md'
       812                                          if target in ('theory_then_file', 'file_then_theory', 'one_source') else
       813                                          'CPP | Solver | solver.cpp')
       814                            elif title in ('Generate prompt:', 'Prompt action:'):
       815                                answer = 'Generate prompt'
       816                            else:
       817                                errors.append(title)
       818                                answer = ''
       819                            connection.sendall((json.dumps({'value': answer}) + '\n').encode())
       820
       821                thread = threading.Thread(target=serve, daemon=True)
       822                thread.start()
       823                environment = os.environ.copy()
       824                environment.update(PICKER_WORKER='1', PICKER_ACTIVE_WIN='', PICKER_SOCKET=server_path,
       825                                   PICKER_GENERATION='theory-flow', XDG_CONFIG_HOME=str(root / 'config'),
       826                                   PATH=str(bindir) + ':' + environment['PATH'])
       827                try:
       828                    process = subprocess.run(['bash', str(tool / 'prompt_picker.sh')], cwd=project,
       829                                             env=environment, capture_output=True, text=True, timeout=10)
       830                finally:
       831                    stop.set()
       832                    server.close()
       833                    thread.join(timeout=1)
       834                self.assertFalse(errors)
       835                self.assertEqual(process.returncode, 0, process.stderr)
       836                return requests, process.stdout
       837
       838        def test_theory_target_opens_sections_without_file_selection(self):
       839            requests, output = self.run_flow(True, 'theory')
       840            titles = [request['arguments'][request['arguments'].index('-p') + 1] for request in requests]
    tests/test_picker_ui.py:740:                (project / 'Theory_Guide.md').write_text('## Transport\n\nSection body.\n\n## Other\n\nUnrelated.\n')
    tests/test_picker_ui.py:855:        self.assertIn('Section body.', output)
    tests/test_picker_ui.py:856:        self.assertNotIn('Unrelated.', output)
    tests/test_picker_ui.py:877:        self.assertIn('Section body.', output)
    tests/test_picker_ui.py:881:        self.assertIn('Section body.', output)
    tests/test_picker_ui.py:882:        self.assertIn('Unrelated.', output)
    tests/test_picker_ui.py:893:        self.assertIn('Section body.', output)
    tests/test_picker_ui.py:894:        self.assertIn('Unrelated.', output)
    tests/test_picker_ui.py:900:        self.assertIn('Section body.', output)
    tests/test_picker_ui.py:1126:                '## Alpha\nSECRET SECTION BODY\n\n### Beta\nSECRET NESTED BODY\n')
    tests/test_picker_ui.py:1127:            (root / 'first.cpp').write_text('SECRET FILE BODY')
    tests/test_picker_ui.py:1128:            (root / 'second.cpp').write_text('SECOND SECRET BODY')
    tests/test_picker_ui.py:1230:        self.assertNotIn('SECRET', output)
    tests/test_picker_ui.py:1263:        self.assertNotIn('SECRET', output)
    ✓ • 0ms

## Activity

    $ nl -ba prompt_picker/prompt_picker.sh | sed -n '640,775p'; rg -n 'THEORY_GUIDE|SELECTED_THEORY' prompt_picker/prompt_picker.sh
       640            "$GIT_SWITCH_BRANCH_ACTION") run_git_prompt_operation git.switch_branch; return 2 ;;
       641            "$GIT_DELETE_CURRENT_BRANCH_ACTION") run_git_prompt_operation git.delete_current_branch; return 2 ;;
       642            "$GIT_DELETE_NAMED_BRANCH_ACTION") run_git_prompt_operation git.delete_named_branch; return 2 ;;
       643        esac
       644        return 0
       645    }
       646
       647    report_prompt_error() {
       648        local message="$1"
       649        printf 'Prompt Picker error: %s\n' "$message" >&2
       650        if command -v notify-send >/dev/null 2>&1; then
       651            notify-send "Prompt Picker error" "$message" -i dialog-error 2>/dev/null || true
       652        fi
       653    }
       654
       655    copy_and_paste_prompt() {
       656        local prompt="$1"
       657        local window_class="" paste_key="shift+Insert" clipboard_tool clipboard_text
       658        local primary_ok=0 focused_win=""
       659        local target_reference_block
       660
       661        target_reference_block=""
       662        [[ "${3:-1}" == 1 ]] && target_reference_block=$(make_selected_target_reference_block)
       663        if [[ -n "$target_reference_block" ]]; then
       664            prompt+=$'\n\n'"$target_reference_block"
       665        fi
       666
       667        if [[ -z "$prompt" ]]; then
       668            report_prompt_error "Generated prompt is empty; nothing was copied or pasted."
       669            return 1
       670        fi
       671
       672        # Keep final execution separate from navigating between stages.
       673        local prompt_key="$prompt" confirmation
       674        local -a confirmation_args=(-dmenu -i -no-custom -p "Prompt action:" -matching normal)
       675        [[ -n "$SELECTION_SUMMARY" ]] && confirmation_args+=(-summary "$SELECTION_SUMMARY")
       676        confirmation=$(printf '%s\n' "Generate prompt" | rofi "${confirmation_args[@]}") || return 1
       677        case "$confirmation" in
       678            "Generate prompt") ;;
       679            *) return 1 ;;
       680        esac
       681
       682        # Always expose the generated prompt to callers and terminal users.
       683        printf '%s\n' "$prompt"
       684
       685        if command -v xclip >/dev/null 2>&1; then
       686            clipboard_tool=xclip
       687            if ! printf '%s' "$prompt" | xclip -selection clipboard 2>/dev/null; then
       688                report_prompt_error "Could not copy the prompt to the clipboard."
       689                return 1
       690            fi
       691            # Shift+Insert uses PRIMARY in VTE terminals and CLIPBOARD in others.
       692            if printf '%s' "$prompt" | xclip -selection primary 2>/dev/null; then
       693                primary_ok=1
       694            fi
       695        elif command -v xsel >/dev/null 2>&1; then
       696            clipboard_tool=xsel
       697            if ! printf '%s' "$prompt" | xsel --clipboard --input; then
       698                report_prompt_error "Could not copy the prompt to the clipboard."
       699                return 1
       700            fi
       701            if printf '%s' "$prompt" | xsel --primary --input; then
       702                primary_ok=1
       703            fi
       704        else
       705            report_prompt_error "No clipboard utility is available; the prompt was printed above."
       706            return 1
       707        fi
       708
       709        if [[ -n "$ACTIVE_WIN" ]]; then
       710            # Let Cinnamon settle before restoring the target window.
       711            # Let focus settle before querying window metadata or sending keys.
       712            sleep 0.25
       713            # Older xdotool versions have no getwindowclassname command. Read the
       714            # actual WM_CLASS with xprop; titles can contain arbitrary project names.
       715            if command -v xprop >/dev/null 2>&1; then
       716                window_class=$(xprop -id "$ACTIVE_WIN" WM_CLASS 2>/dev/null || true)
       717                window_class="${window_class##*, \"}"
       718                window_class="${window_class%\"}"
       719            else
       720                window_class=$(xdotool getwindowclassname "$ACTIVE_WIN" 2>/dev/null || true)
       721            fi
       722            window_class="${window_class,,}"
       723
       724            # A bare Ctrl+V can reach a terminal application as image paste. Ask
       725            # the terminal to paste text with Shift+Insert instead, preserving its
       726            # bracketed-paste handling for multiline prompts. Never type newlines.
       727            case "$window_class" in
       728                code|code-oss|vscode|visual-studio-code|vscodium|codium|"code - insiders"|\
       729                gedit|org.gnome.gedit|org.gnome.texteditor|xed|kate|mousepad|\
       730                google-chrome|chromium|chromium-browser|firefox)
       731                    paste_key="ctrl+v"
       732                    ;;
       733                *terminal*|*ghostty*|*wezterm*|kitty|alacritty|terminator|tilix|\
       734                konsole|xterm|uxterm|urxvt|rxvt|st|st-256color|sakura)
       735                    paste_key="${PROMPT_PICKER_PASTE_KEY:-shift+Insert}"
       736                    ;;
       737                *)
       738                    # Shift+Insert is also a text-paste shortcut in GUI toolkits.
       739                    paste_key="${PROMPT_PICKER_PASTE_KEY:-shift+Insert}"
       740                    ;;
       741            esac
       742
       743            if [[ "${paste_key,,}" == "shift+insert" ]] && ((primary_ok == 0)); then
       744                report_prompt_error "Could not copy the prompt to PRIMARY; automatic paste was skipped."
       745                return 1
       746            fi
       747
       748            if [[ "$clipboard_tool" == xclip ]]; then
       749                clipboard_text=$(xclip -selection clipboard -o 2>/dev/null || true)
       750            else
       751                clipboard_text=$(xsel --clipboard --output 2>/dev/null || true)
       752            fi
       753            if [[ -z "$prompt" || -z "$clipboard_text" ]]; then
       754                report_prompt_error "The prompt is not available on the clipboard."
       755                return 1
       756            fi
       757            # Activate synchronously so the paste key cannot land in the picker.
       758            if ! xdotool windowactivate --sync "$ACTIVE_WIN" 2>/dev/null; then
       759                printf '%s\n' 'Could not focus the original window; the prompt is on the clipboard.' >&2
       760                return 1
       761            fi
       762            sleep 0.05
       763            focused_win=$(xdotool getactivewindow 2>/dev/null || true)
       764            if [[ "$focused_win" != "$ACTIVE_WIN" ]]; then
       765                printf '%s\n' 'Focus changed before paste; the prompt is on the clipboard.' >&2
       766                return 1
       767            fi
       768            if ! xdotool key --clearmodifiers "$paste_key" 2>/dev/null; then
       769                printf '%s\n' 'Could not paste the prompt; it is on the clipboard.' >&2
       770                return 1
       771            fi
       772        fi
       773    }
       774
       775    load_theory_guide_sections() {
    140:THEORY_GUIDE_INDEX_ACTION="Theory Guide Sections"
    145:THEORY_GUIDE_PROMPTS_ACTION="11. Theory Guide Sections"
    146:CREATE_THEORY_GUIDE_SECTIONS_ACTION="Create"
    147:UPDATE_THEORY_GUIDE_SECTIONS_ACTION="Update"
    152:THEORY_GUIDE_INDEX=""
    153:SELECTED_THEORY_SECTIONS_BLOCK=""
    154:SELECTED_THEORY_SECTION_LINES=""
    893:    if [[ -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]]; then
    895:        block+="$SELECTED_THEORY_SECTIONS_BLOCK"
    898:    if [[ -n "$SELECTED_TARGET_FILE_PATHS" && -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]]; then
    928:    if [[ -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]]; then
    947:    load_theory_guide_sections "$THEORY_GUIDE_INDEX" || {
    948:        report_prompt_error "Could not load sections from $THEORY_GUIDE_INDEX. Fix the malformed index rows and try again."
    958:        case $'\n'"$SELECTED_THEORY_SECTION_LINES"$'\n' in
    960:            *) SELECTED_THEORY_SECTION_LINES+="${SELECTED_THEORY_SECTION_LINES:+$'\n'}$selected_line" ;;
    963:    SELECTED_THEORY_SECTIONS_BLOCK=$(make_theory_sections_block "$SELECTED_THEORY_SECTION_LINES") || return 1
    964:    [[ -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]]
    984:        SELECTED_THEORY_SECTIONS_BLOCK=""
    985:        SELECTED_THEORY_SECTION_LINES=""
    990:    if [[ "$selection_role" == "target" && ( -n "$THEORY_GUIDE_INDEX" || "${SYNC_SELECTION:-0}" == 1 ) ]]; then
    998:            [[ -n "$THEORY_GUIDE_INDEX" ]] && source_options+=$'\n'"$THEORY_GUIDE_INDEX_ACTION"
    999:            if [[ -n "$selected_file_paths$SELECTED_THEORY_SECTION_LINES" ]]; then
    1005:                "$THEORY_GUIDE_INDEX_ACTION")
    1033:        [[ -n "$SELECTED_TARGET_FILES$SELECTED_THEORY_SECTIONS_BLOCK" ]] || return 1
    1078:    local SELECTED_THEORY_SECTIONS_BLOCK="" SELECTED_THEORY_SECTION_LINES=""
    1090:    SYNC_SELECTED_SECTIONS="$SELECTED_THEORY_SECTION_LINES"
    1139:        "$CFD_PROMPTS_ACTION" "$FILE_OPERATIONS_PROMPTS_ACTION" "$THEORY_GUIDE_PROMPTS_ACTION")
    1212:        theory_sections.create) PROMPT_DEF_CATEGORY="$THEORY_GUIDE_PROMPTS_ACTION"; PROMPT_DEF_NAME="$CREATE_THEORY_GUIDE_SECTIONS_ACTION"; PROMPT_DEF_BODY=$(make_theory_guide_sections_prompt) ;;
    1213:        theory_sections.update) PROMPT_DEF_CATEGORY="$THEORY_GUIDE_PROMPTS_ACTION"; PROMPT_DEF_NAME="$UPDATE_THEORY_GUIDE_SECTIONS_ACTION"; PROMPT_DEF_BODY=$(make_update_theory_guide_sections_prompt) ;;
    1463:            '10. Theory Guide Sections:11. Theory Guide Sections') PROMPT_DEF_CATEGORY="$THEORY_GUIDE_PROMPTS_ACTION" ;;
    1619:        "$FILE_OPERATIONS_PROMPTS_ACTION" "$THEORY_GUIDE_PROMPTS_ACTION")
    1748:    local SELECTED_TARGET_FILES="" SELECTED_TARGET_FILE_PATHS="" SELECTED_THEORY_SECTIONS_BLOCK="" SELECTED_THEORY_SECTION_LINES=""
    1753:        if [[ ( "$configured" == Theory_Guide_Sections.md || "$configured" == Both ) && -n "$THEORY_GUIDE_INDEX" ]]; then
    1754:            options+="${options:+$'\n'}$THEORY_GUIDE_INDEX_ACTION"
    1760:        [[ -n "$files$SELECTED_THEORY_SECTION_LINES" ]] && options+=$'\nDone'
    1773:            "$THEORY_GUIDE_INDEX_ACTION")
    1774:                [[ "$configured" == Theory_Guide_Sections.md || "$configured" == Both ]] && [[ -n "$THEORY_GUIDE_INDEX" ]] || return 1
    1777:            Done) [[ -n "$files$SELECTED_THEORY_SECTION_LINES" ]] || continue; break ;;
    1782:    CUSTOM_SELECTED_SECTIONS="$SELECTED_THEORY_SECTION_LINES"
    2055:    chosen_action=$(show_prompt_submenu "Theory Guide Sections:" "$CREATE_THEORY_GUIDE_SECTIONS_ACTION" "$UPDATE_THEORY_GUIDE_SECTIONS_ACTION") || return 0
    2059:        "$CREATE_THEORY_GUIDE_SECTIONS_ACTION") copy_and_paste_prompt "$(make_theory_guide_sections_prompt)"; return 2 ;;
    2060:        "$UPDATE_THEORY_GUIDE_SECTIONS_ACTION") copy_and_paste_prompt "$(make_update_theory_guide_sections_prompt)"; return 2 ;;
    2216:            if [[ -z "$SELECTED_TARGET_FILE_PATHS" && -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]]; then
    2218:            elif [[ -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]] && ! selected_theory_guide_file_is_targeted; then
    2229:            if [[ -z "$SELECTED_TARGET_FILE_PATHS" && -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]]; then
    2231:            elif [[ -n "$SELECTED_THEORY_SECTIONS_BLOCK" ]] && ! selected_theory_guide_file_is_targeted; then
    2326:        if [[ "$chosen_action" == "$THEORY_GUIDE_PROMPTS_ACTION" ]]; then
    2535:    THEORY_GUIDE_INDEX="$(dirname -- "$FILE_PATH")/Theory_Guide_Sections.md"
    2536:    [[ -f "$THEORY_GUIDE_INDEX" && -f "$(dirname -- "$FILE_PATH")/Theory_Guide.md" ]] || THEORY_GUIDE_INDEX=""
    ✓ • 0ms

## Assistant

The manifest can be added as an optional catalog loaded **after** a project is selected through its inventory. One current mismatch needs to be addressed in the design: root discovery prefers `FILEPATH.md`, but also accepts `file_path.md`, `file_path`, and `file_path.txt`. Enforcing the stated `FILEPATH.md`-only rule in the next coding step means removing that fallback. A manifest must never qualify or reveal a project root.

## 1. Current implementation

| Responsibility | Current code |
|---|---|
| Root discovery | `find_target_in_dir()` checks for inventory candidates; `search_pid_tree_for_targets()` checks the active window’s process tree. Top-level calls search the working directory, that process tree, and the script directory. See [prompt_picker.sh](/home/amir/Documents/dev-toolbox/prompt_picker/prompt_picker.sh:38). |
| Project-root choice | When multiple candidates are found, the script shows “Select project inventory:” with each inventory’s containing directory and resolved path. See [prompt_picker.sh](/home/amir/Documents/dev-toolbox/prompt_picker/prompt_picker.sh:81). |
| `FILEPATH.md` parsing | `get_file_menu_list()` builds menu rows; `parse_menu_line()`, `describe_menu_line()`, and `make_raw_desc()` interpret and describe them. See [prompt_picker.sh](/home/amir/Documents/dev-toolbox/prompt_picker/prompt_picker.sh:2361). |
| Theory index resolution and parsing | After inventory selection, the script checks for `Theory_Guide_Sections.md` and `Theory_Guide.md` beside the selected inventory. `load_theory_guide_sections()` parses the index, and `select_theory_guide_sections()` collects selections. See [prompt_picker.sh](/home/amir/Documents/dev-toolbox/prompt_picker/prompt_picker.sh:775) and [prompt_picker.sh](/home/amir/Documents/dev-toolbox/prompt_picker/prompt_picker.sh:2534). |
| Source selection | `select_prompt_target_files()` presents the source chooser for target selection; `select_sync_entities()` reuses it for Sync; `select_custom_entities()` handles saved prompts. See [prompt_picker.sh](/home/amir/Documents/dev-toolbox/prompt_picker/prompt_picker.sh:973), [prompt_picker.sh](/home/amir/Documents/dev-toolbox/prompt_picker/prompt_picker.sh:1075), and [prompt_picker.sh](/home/amir/Documents/dev-toolbox/prompt_picker/prompt_picker.sh:1746). |
| Prompt generation | `make_theory_sections_block()`, `make_sync_entities_block()`, and `make_selected_target_reference_block()` render selected references; `run_prompt_with_settings()` assembles custom prompts; `copy_and_paste_prompt()` appends selected references and handles final confirmation. See [prompt_picker.sh](/home/amir/Documents/dev-toolbox/prompt_picker/prompt_picker.sh:856), [prompt_picker.sh](/home/amir/Documents/dev-toolbox/prompt_picker/prompt_picker.sh:1093), and [prompt_picker.sh](/home/amir/Documents/dev-toolbox/prompt_picker/prompt_picker.sh:655). |
| Root-picker rendering and navigation | `select_root_files()` puts Prompts first and inventory rows after it. The GTK front end renders requests and manages selection, Done, confirmation, and Back behavior through `PickerWindow` methods including `populate()`, `accept()`, and `key_pressed()`. See [prompt_picker.sh](/home/amir/Documents/dev-toolbox/prompt_picker/prompt_picker.sh:2546) and [picker_ui.py](/home/amir/Documents/dev-toolbox/prompt_picker/picker_ui.py:525). |

## 2. Existing source formats and prompt references

The checkout contains `FILEPATH.md`, but no local `Theory_Guide_Sections.md`; the tests provide representative theory-index fixtures.

- **`FILEPATH.md`:** The existing parser reads pipe-delimited rows, skips blank lines, comment lines beginning with `#`, and lines beginning with dashes or equals. It trims the first three fields. When those three fields are nonempty, they become `TYPE | LABEL | PATH`; if only the first field is nonempty, the whole row is exposed through the parser’s raw-row fallback. This describes the current behavior; it is not a reason to replace the parser with a guessed schema. The local inventory contains three-field rows, while [test_picker_ui.py](/home/amir/Documents/dev-toolbox/tests/test_picker_ui.py:730) has additional representative inventory fixtures.
- **Theory section index:** The parser looks for a Markdown table whose first header cell is `Section Title` and that has a `Level` column; it permits other columns. It requires linked titles of the form `[title](Theory_Guide.md#anchor)` and levels `H1` through `H6`. The tests include tables with and without a `Last Updated` column. See [prompt_picker.sh](/home/amir/Documents/dev-toolbox/prompt_picker/prompt_picker.sh:800) and [test_picker_ui.py](/home/amir/Documents/dev-toolbox/tests/test_picker_ui.py:734).

The final prompt carries references, not file or section contents:

- A normal inventory row contributes its path. The initial root-file action describes selected rows using label and path, joined with `And`; target and reference blocks list selected paths.
- A selected theory section contributes its heading, level, source file, anchor, and index link, plus instructions for locating the range in the guide. The picker code does not read the guide body while building that reference. Sync tests already check that fixture secrets do not enter the prompt. There is an apparent inconsistency to resolve in the test suite: some theory-flow tests expect fixture text such as `Section body.` in the output, although the inspected selection and rendering code only emits section metadata. See [test_picker_ui.py](/home/amir/Documents/dev-toolbox/tests/test_picker_ui.py:838) and [test_picker_ui.py](/home/amir/Documents/dev-toolbox/tests/test_picker_ui.py:1213).

## 3. Proposed normalized contract

Keep **what a source is**, **what an item points to**, and **what the prompt should say** as separate fields. IDs must not depend on menu position or display text.

```text
Source {
  id: stable source ID,
  displayLabel: human-facing source name,
  origin: { kind: "builtin" | "manifest", path: source-definition path },
  parser: { type, options },
  allowedRoles: ["target", "reference"]
}

SourceItem {
  id: stable item ID within the source,
  sourceId: source ID,
  displayLabel: menu text,
  origin: { path: source-file path, line?: diagnostic line number },
  locator: file path | section path + heading + level + anchor,
  allowedRoles: roles inherited from the source,
  promptReference: tagged file or section locator
}
```

For file items, derive identity from the source ID and normalized path. For section items, derive it from the source ID and content path plus anchor. Use row numbers for diagnostics, not identity. Duplicate item identities should be rejected or coalesced deterministically before showing the menu.

The prompt reference should remain explicit and small. For example, a file reference carries a path; a section reference carries a content path, heading, level, anchor, and index path. The renderer may add role-specific instructions, such as read-only reference wording, but must not copy full source text.

The UI currently returns selected row strings. To avoid collisions when two items share a label, add an internal identity sidecar to the menu request and return the selected item IDs to the shell while keeping the displayed labels unchanged.

## 4. Minimal manifest schema and validation

A version 1 manifest could look like this:

```json
{
  "version": 1,
  "sources": [
    {
      "id": "api-files",
      "path": "docs/FILEPATH.md",
      "displayName": "API files",
      "parser": {
        "type": "filepath_inventory",
        "options": {}
      },
      "allowedRoles": ["target", "reference"]
    },
    {
      "id": "guide-sections",
      "path": "docs/Guide_Sections.md",
      "displayName": "Guide sections",
      "parser": {
        "type": "markdown_section_table",
        "options": {
          "contentPath": "docs/Guide.md"
        }
      },
      "allowedRoles": ["reference"]
    }
  ]
}
```

Read `.prompt_sources.json` only at the exact path under the already selected root. Resolve source paths relative to that root; reject absolute paths and paths whose resolved location escapes the root, including through symlinks.

Require a supported integer `version`, unique nonempty source IDs, nonempty display names, a supported parser type, parser-valid options, and a nonempty list of `target` and/or `reference` roles. Disable every source entry sharing a duplicate ID rather than selecting one by manifest order. If a parser produces duplicate item IDs, do not expose an ambiguous choice.

If the manifest is absent, retain the current built-in source behavior. If it is malformed or has an unsupported version, report it and keep the built-ins usable. If an individual source file or its required content file is missing, omit that source and report the problem; do not fail the picker. Unknown parser types should disable only their entries. None of these cases should affect root discovery.

## 5. Parser types justified by the inspected formats

Version 1 should support only:

- **`filepath_inventory`**, implemented by reusing the existing `get_file_menu_list()` behavior, including its current row and raw-row handling. Keep the built-in `FILEPATH.md` path on that same parser.
- **`markdown_section_table`**, based on the observed linked-title and heading-level table format. It should retain the current header and row validation. A `contentPath` option can parameterize the currently hard-coded `Theory_Guide.md` link target for additional indexes; the built-in Theory source can continue to use its existing path.

There is no inspected basis for adding CSV, YAML, arbitrary JSON-content, or generic line-list parsers. JSON here is the manifest format, not evidence that JSON should be a source parser.

## 6. Two coding steps and required tests

1. **Add the source catalog foundation.** Enforce `FILEPATH.md`-only root discovery by removing the legacy filename fallback; do not inspect manifests during discovery. After root selection, load that root’s manifest and normalize the existing built-ins plus configured sources. Keep the current `get_file_menu_list()` parser as the `filepath_inventory` implementation. Add tests for root discovery, manifest scope, schema errors, path containment, missing files, duplicate IDs, parser output, and the no-manifest behavior.

2. **Connect the catalog to selection and prompt rendering.** Offer role-eligible sources through the existing chooser, retain separate target and reference collection, and render each selected item from its `promptReference`. Keep the existing Enter, Done visibility, explicit source-chooser Done, final prompt confirmation, and Back behavior. Add UI-flow tests for target-only/reference-only sources, mixed sources in either order, duplicate labels, empty selections, prompt references without source bodies, and navigation/Done behavior. Run the existing theory, Sync, root multi-select, and GUI keyboard-flow tests as regression coverage.

One scope choice remains for Add/Edit Prompt: its saved source settings are currently global, while manifest source IDs belong to individual roots. I recommend adding a dynamic “available manifest sources” setting that expands against the selected root and the chosen role, while preserving existing saved settings. That avoids binding a global prompt definition to a source ID that may mean something different in another project. No files were changed and no tests were run during this inspection.
