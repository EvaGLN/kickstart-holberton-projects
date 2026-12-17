<html lang="en" data-dark-theme-enabled="true"><head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <!-- The above 3 meta tags *must* come first in the head; any other head content must come *after* these tags -->
    <meta name="description" content="">
    <meta name="google" content="notranslate">
    <title>Project: Portfolio Project - Technical Documentation (Stage 3) | Holberton Virtual Campus, France Intranet</title>
      <style data-tippy-stylesheet="">.tippy-box[data-animation=fade][data-state=hidden]{opacity:0}[data-tippy-root]{max-width:calc(100vw - 10px)}.tippy-box{position:relative;background-color:#333;color:#fff;border-radius:4px;font-size:14px;line-height:1.4;white-space:normal;outline:0;transition-property:transform,visibility,opacity}.tippy-box[data-placement^=top]>.tippy-arrow{bottom:0}.tippy-box[data-placement^=top]>.tippy-arrow:before{bottom:-7px;left:0;border-width:8px 8px 0;border-top-color:initial;transform-origin:center top}.tippy-box[data-placement^=bottom]>.tippy-arrow{top:0}.tippy-box[data-placement^=bottom]>.tippy-arrow:before{top:-7px;left:0;border-width:0 8px 8px;border-bottom-color:initial;transform-origin:center bottom}.tippy-box[data-placement^=left]>.tippy-arrow{right:0}.tippy-box[data-placement^=left]>.tippy-arrow:before{border-width:8px 0 8px 8px;border-left-color:initial;right:-7px;transform-origin:center left}.tippy-box[data-placement^=right]>.tippy-arrow{left:0}.tippy-box[data-placement^=right]>.tippy-arrow:before{left:-7px;border-width:8px 8px 8px 0;border-right-color:initial;transform-origin:center right}.tippy-box[data-inertia][data-state=visible]{transition-timing-function:cubic-bezier(.54,1.5,.38,1.11)}.tippy-arrow{width:16px;height:16px;color:#333}.tippy-arrow:before{content:"";position:absolute;border-color:transparent;border-style:solid}.tippy-content{position:relative;padding:5px 9px;z-index:1}</style><link rel="stylesheet" href="https://use.typekit.net/xgz4ilr.css">
      <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/3.5.2/animate.min.css">
      <link rel="stylesheet" href="/assets/application-ba9441cbf7f976aad6e3647bc6bbb7e2670329e3812b97602330327ceb1fcc2b.css" media="all">
      <script type="text/javascript" async="" src="https://www.googletagmanager.com/gtag/js?id=G-E61MDMQF4S&amp;cx=c&amp;_slc=1"></script><script async="" src="//www.google-analytics.com/analytics.js"></script><script src="https://www.gstatic.com/charts/loader.js"></script>
      <meta name="action-cable-url" content="/cable">
      <script src="/assets/application-ce25d5dde99c59ceabd1d4abaf164cc74384ba3d562b048d661323f2304b0d4d.js"></script>
      <link rel="icon" type="image/x-icon" href="/favicon.ico">
      <meta name="csrf-param" content="authenticity_token">
<meta name="csrf-token" content="-OopP62KXJHOFZ8YAEz4apCxjyN-lYgPT5nvKchgfMnzbWwxu8Nu5KCFLMTz0tMYWjKBuRtakq1jUQjrwv5L8w">
      <link rel="apple-touch-icon" href="/apple-touch-icon.png">
      <!-- Google OAuth -->
        <script src="https://accounts.google.com/gsi/client" async="" defer=""></script>
      <!-- Select2 -->
      <link href="https://cdn.jsdelivr.net/npm/select2@4.1.0-rc.0/dist/css/select2.min.css" rel="stylesheet">
      <script src="https://cdn.jsdelivr.net/npm/select2@4.1.0-rc.0/dist/js/select2.min.js"></script>
      <!-- HTML5 shim and Respond.js for IE8 support of HTML5 elements and media queries -->
      <!--[if lt IE 9]>
        <script src="https://oss.maxcdn.com/html5shiv/3.7.2/html5shiv.min.js"></script>
        <script src="https://oss.maxcdn.com/respond/1.4.2/respond.min.js"></script>
      <![endif]-->
      <!-- Store user timezone -->
    <script>
      Cookies.set('timezone', (new Date()).getTimezoneOffset() / -60.0);
      // Store locale and translations for JavaScript components
      window.I18n = window.I18n || {};
      window.I18n.locale = 'en';
      window.I18n.t = function(key, defaultValue) {
        const translations = {"projects.metadata.by":"By","projects.metadata.weight":"Weight","projects.metadata.manual_review_behavior":"Manual review behavior","projects.metadata.synchronous_manual_review":"Synchronous manual review","projects.metadata.synchronous_tooltip":"Synchronous (Interview mode): Student and reviewer need to review the project together.","projects.metadata.asynchronous_manual_review":"Asynchronous manual review","projects.metadata.project_to_be_done_in_teams":"Project to be done in teams of %{count} people","projects.metadata.your_team":"(your team: %{members})","projects.metadata.ongoing_project_started":"Ongoing project - started","projects.metadata.must_end_by":", must end by","projects.metadata.project_will_start":"Project will start","projects.metadata.ongoing_second_chance":"Ongoing second chance project - started","projects.metadata.project_over":"Project over - took place from","projects.metadata.to":"to","projects.metadata.you_are_done_with":"- you're done with","projects.metadata.of_tasks":"% of tasks.","projects.metadata.was_released_at":"was released at","projects.metadata.will_be_released_at":"will be released at","projects.metadata.manual_qa_review_done":"Manual QA review was done by","projects.metadata.on":"\u003cspan class=\"translation_missing\" title=\"translation missing: en.projects.metadata.on\"\u003eOn\u003c/span\u003e","projects.metadata.manual_qa_review_must_be_done":"Manual QA review must be done","projects.metadata.request_when_done":"(request it when you are done with the project)","projects.metadata.synchronous_manual_review_note":"Synchronous manual review:","projects.metadata.you_and_reviewer_together":"you and the reviewer need to review the project together","projects.metadata.auto_review_launched_deadline":"An auto review will be launched at the deadline","projects.review.please_review_all_manual_checks":"Please review all the","projects.review.manual_checks":"manual checks","projects.review.before_launch":"before you launch the project review.","projects.review.please_review_all_tasks":"Please review","projects.review.all_the_tasks":"all the tasks","projects.review.before_peer_review":"before you start the peer review.","projects.review.processing_wait":"Processing... Please wait...","projects.review.go_to_home":"Go to home","projects.review.reviewing_all_tasks":"Reviewing all the tasks","projects.review.review_all_tasks":"Review all the tasks","projects.review.preparing_manual_review":"Preparing your manual review","projects.review.ready_for_review":"Ready for my review","projects.review.open_next_project":"Open the next project","projects.review.skip_project":"Skip this project","projects.review.connect_with_peers":"Connect with","projects.review.one_of_your_peers":"one of your peers","projects.review.now_to_review":"now to review your work together.","projects.review.contact_one_of_peers":"Contact one of your peers","projects.review.manual_qa_review_was_done_by":"Manual QA review was done by","projects.review.manual_qa_review_must_be_done":"Manual QA review must be done","projects.review.request_when_done_project":"(request it when you are done with the project)","projects.review.synchronous_manual_review_note":"Synchronous manual review:","projects.review.you_and_reviewer_together":"you and the reviewer need to review the project together","projects.review.auto_review_launched_deadline":"An auto review will be launched at the deadline","sandboxes.section_containers_heading":"Sandboxes","sandboxes.section_containers_subtitle":"Spin up Linux environments, open a web terminal, and run your projects in isolation.","sandboxes.section_containers_empty_hint":"Create a new sandbox to get started. Pick an image from the panel on the right.","sandboxes.my_ssh_keys":"My SSH Keys","sandboxes.section_ssh_subtitle":"Add the public keys that are authorized on your sandboxes for SSH access.","sandboxes.section_vpn_heading":"VPN","sandboxes.section_vpn_subtitle":"One OpenVPN profile per region. Download and import it into your VPN client.","sandboxes.no_ssh_keys_yet":"No SSH keys yet!","sandboxes.no_ssh_keys_hint":"Add an SSH key to connect to your sandboxes via SSH.","sandboxes.add_ssh_key":"Add SSH key","sandboxes.ssh_key_title_placeholder":"Title (e.g. My laptop)","sandboxes.ssh_key_placeholder":"Paste your SSH public key (ssh-rsa, ssh-ed25519, or ecdsa-sha2-...)","sandboxes.adding":"Adding...","sandboxes.cancel":"Cancel","sandboxes.delete_ssh_key":"Delete SSH key","sandboxes.ssh_key_invalid_format":"Key must start with ssh-rsa, ssh-ed25519, or ecdsa-sha2-","sandboxes.ssh_key_add_error":"Failed to add SSH key","sandboxes.ssh_key_delete_error":"Failed to delete SSH key","sandboxes.no_vpn_yet":"No VPN configurations yet!","sandboxes.no_vpn_hint":"Create a VPN configuration per region to connect to COD networks.","sandboxes.add_vpn":"Create VPN configuration","sandboxes.delete_vpn":"Delete VPN configuration","sandboxes.download_vpn":"Download configuration","sandboxes.vpn_region_label":"Region","sandboxes.vpn_select_region":"Choose a region","sandboxes.vpn_creating":"Creating...","sandboxes.vpn_create_error":"Failed to create VPN configuration","sandboxes.vpn_delete_error":"Failed to delete VPN configuration","sandboxes.vpn_download_error":"Failed to download VPN configuration","sandboxes.vpn_all_regions":"You already have a VPN configuration in every available region.","sandboxes.vpn_created_label":"Created","sandboxes.vpn_expires_label":"Expires","sandboxes.error_fetching":"Error while fetching sandboxes. Try again later.","sandboxes.error_creating":"Error while creating the sandbox. Try again later.","sandboxes.creating_sandbox":"Creating sandbox","sandboxes.loading":"Loading...","sandboxes.new_sandbox":"New sandbox","sandboxes.no_sandboxes_yet":"No sandboxes yet!","sandboxes.minutes_remaining":"minutes remaining","sandboxes.add_more_time":"Add more time","sandboxes.delete_sandbox":"Delete sandbox","sandboxes.generating_ssh_config":"Generating ssh config...","sandboxes.status_pending":"PENDING","sandboxes.status_running":"RUNNING","sandboxes.status_creating":"CREATING","sandboxes.status_destroying":"DESTROYING","sandboxes.ttyd_explanation":"This button opens a web-based terminal in a new tab, giving you direct command-line access to your sandbox.","sandboxes.ttyd_usage":"You can use this terminal just like a regular terminal: run commands, edit files, compile code, etc.","sandboxes.ttyd_safari_warning":"⚠️ Warning: This web terminal does not work in Safari. Please use Chrome, Firefox, or Edge instead.","sandboxes.ttyd_tooltip":"Open web terminal in a new tab","sandboxes.ttyd_tooltip_safari":"This web terminal does not work in Safari. Use Chrome, Firefox, or Edge instead.","sandboxes.web_terminal":"Web terminal","sandboxes.http_port_80_explanation":"This button opens a new tab in your browser to port 80 of the sandbox.","sandboxes.http_port_80_no_service":"By default, no service is listening on this port, so if you want to test your website for example, you need to start a web server first.","sandboxes.http_port_80_examples":"Examples:","sandboxes.http_port_80_python":"Using Python","sandboxes.http_port_80_nginx":"Or install and start nginx","sandboxes.network_informations":"Network information","sandboxes.network_hostname":"Hostname","sandboxes.network_local_ip":"Local IP","common.help":"Help","projects.score_mandatory_tasks":"Score Mandatory Tasks","projects.score_advanced_tasks":"Score Advanced Tasks","projects.advanced":"Advanced","projects.advanced_abbr":"Advan.","projects.quiz.hide_quiz":"(Hide quiz)","projects.quiz.show_quiz":"(Show quiz)","projects.review.score":"Score","projects.review.congratulations_made_it":"Congratulations! You made it!","projects.review.still_tasks_to_work_on":"Still some tasks to work on!","projects.review.good_job_can_grab_points":"Good job! You can still grab some points!","projects.show.my_peers":"My peers:","projects.show.from_other_cohorts":"From other cohorts:","projects.show.load_from_other_cohorts":"Load from other cohorts","tasks.please_enter_answer_before_correction":"Please enter your answer before running the correction.","tasks.enter_your_text_here":"Enter your text here...","tasks.task_text_load_failed_placeholder":"Failed to load content. You can still enter new text.","tasks.checks_completed":"Checks completed","tasks.congratulations":"Congratulations!","tasks.all_tests_passed_success":"All tests passed successfully!","tasks.ready_for_next_mission":"You are ready for your next mission!","tasks.some_checks_failing":"Some checks are failing. Make sure you fix them before starting a new review","tasks.you_got_this":"You got this!","tasks.result":"Result:","tasks.close":"Close","tasks.requirement":"Requirement","tasks.correct_output_of_code":"Correct output of your code","tasks.efficiency":"Efficiency","tasks.correct_answer":"Correct answer:","tasks.correct_answer_short":"Correct answer","tasks.success":"success","tasks.fail":"fail","tasks.skipped_previous_check_failed":"Skipped - previous check failed","tasks.skipped_previous_check_failed_prefix":"Skipped - previous check failed - ","tasks.resetting_quiz":"Resetting quiz...","tasks.generating_quiz":"Generating quiz...","tasks.live_coding_fullscreen":"Full screen","tasks.live_coding_exit_fullscreen":"Exit full screen","tasks.live_coding_saving":"Saving…","tasks.live_coding_running":"Running…","tasks.live_coding_resize_panes":"Resize editor and console panes","tasks.live_coding_preview":"Preview","tasks.live_coding_preview_refresh":"Refresh","tasks.live_coding_preview_unavailable":"Preview unavailable.","tasks.live_coding_resetting":"Resetting…","tasks.live_coding_reset_confirm":"Reset all files to the starter templates? Unsaved changes will be lost.","tasks.live_coding_save_failed":"Save failed","tasks.live_coding_reset_failed":"Reset failed","tasks.live_coding_run_failed":"Run failed.","tasks.live_coding_run_timeout":"Timed out waiting for checker result.","tasks.live_coding_run_status_error":"Could not load run status.","tasks.live_coding_run_connection_lost":"Lost connection while waiting for checker result.","tasks.live_coding_editor_unavailable":"Editor unavailable","tasks.live_coding_run_command_missing":"Run command is not configured for this task.","tasks.live_coding_empty_output":"(empty)","tasks.live_coding_task_position":"Task %{position}","tasks.correction_request":"correction request","tasks.correction_requests":"correction requests","reefineries.student_interview.show":"show","reefineries.student_interview.hide":"hide","reefineries.student_interview.keep_holding":"Keep holding...","reefineries.student_interview.confirm":"Are you sure?","reefineries.student_interview.time_left":"Time Left:","reefineries.student_interview.hour":"hour","reefineries.student_interview.hours":"hours","reefineries.student_interview.minute":"minute","reefineries.student_interview.minutes":"minutes","reefineries.student_interview.current_progress":"Current progress:","reefineries.student_interview.duration":"Duration:","reefineries.student_interview.need_more_context":"Need more context? access to the project","reefineries.student_interview.instructions":"Instructions:","reefineries.student_interview.submit":"Submit"};
        return translations[key] || defaultValue || key;
      };
    </script>
      <!-- Prevent flash of white in dark mode -->
    <script>
      (function() {
        // Simple cookie reader that doesn't depend on external libraries
        function getCookie(name) {
          var value = "; " + document.cookie;
          var parts = value.split("; " + name + "=");
          if (parts.length === 2) return parts.pop().split(";").shift();
          return null;
        }
        
        // Check if dark mode is enabled via cookie preference
        var darkModeEnabled = false;
        
        // Check cookie preference first (user override)
        var cookieValue = getCookie('dark_mode_enabled');
        if (cookieValue === 'true') {
          darkModeEnabled = true;
        } else if (cookieValue === 'false') {
          darkModeEnabled = false;
        } else {
          // If no cookie preference, default to disabled (user can toggle it on)
          darkModeEnabled = false;
        }
        
        // Apply dark mode immediately if enabled
        if (darkModeEnabled) {
          document.documentElement.classList.add('dark-mode');
          // Also add to body when it exists (for immediate effect)
          if (document.body) {
            document.body.classList.add('dark-mode');
          } else {
            // If body doesn't exist yet, wait for it
            var observer = new MutationObserver(function(mutations) {
              if (document.body) {
                document.body.classList.add('dark-mode');
                observer.disconnect();
              }
            });
            observer.observe(document.documentElement, { childList: true });
          }
        }
      })();
    </script>
      <!-- ChatBot -->
        <link rel="stylesheet" href="https://clippy.hbtn.io/static/client/css/all.min.css">
        <script src="https://clippy.hbtn.io/static/client/js/all.min.js"></script>
      <!-- intro.js for interactive onboarding -->
        <script src="https://unpkg.com/intro.js/minified/intro.min.js"></script>
        <link rel="stylesheet" href="https://unpkg.com/intro.js/minified/introjs.min.css" media="screen">
      <!-- Microsoft Entra ID (MSAL) — load before webpack pack that initializes sign-in -->
      <!-- React -->
      <script src="/packs/js/application-5644b335302142d1d289.js"></script>
      <link rel="stylesheet" href="/packs/css/application-67dc439c.css" media="screen">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css">
      <!-- Highlight.js for syntax highlighting -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/default.min.css">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/python.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/javascript.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/ruby.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/bash.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/shell.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/json.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/xml.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/css.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/sql.min.js"></script>
  <!-- KaTeX for math rendering -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.css">
  <script defer="" src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.js"></script>
  <script defer="" src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/contrib/auto-render.min.js"></script>
  <script>
    // Initialize highlight.js and KaTeX on page load and for dynamically added content
    function initializeHighlightAndMath() {
      // Highlight code blocks
      if (typeof hljs !== 'undefined') {
        document.querySelectorAll('pre code').forEach(function(block) {
          // Skip if already highlighted to avoid warnings
          if (!block.dataset.highlighted) {
            hljs.highlightElement(block);
          }
        });
      }
      
      // Render math expressions with KaTeX
      if (typeof katex !== 'undefined') {
        document.querySelectorAll('.katex-inline, .katex-display').forEach(function(element) {
          var mathContent = element.getAttribute('data-math');
          if (mathContent && !element.hasAttribute('data-rendered')) {
            try {
              if (element.classList.contains('katex-display')) {
                katex.render(mathContent, element, { displayMode: true, throwOnError: false });
              } else {
                katex.render(mathContent, element, { displayMode: false, throwOnError: false });
              }
              element.setAttribute('data-rendered', 'true');
            } catch (e) {
              console.error('KaTeX rendering error:', e, 'Content:', mathContent);
            }
          }
        });
      }
    }
    
    document.addEventListener('DOMContentLoaded', initializeHighlightAndMath);
    
    // Also initialize when content is dynamically added (e.g., collapsed sections, tabs)
    if (typeof jQuery !== 'undefined') {
      jQuery(document).on('shown.bs.collapse shown.bs.tab', function() {
        setTimeout(initializeHighlightAndMath, 100);
      });
    }
  </script>

  <style id="googleidentityservice_button_styles">.qJTHM{-moz-user-select:none;-webkit-user-select:none;-ms-user-select:none;color:#202124;direction:ltr;-webkit-touch-callout:none;font-family:Roboto-Regular,arial,sans-serif;-webkit-font-smoothing:antialiased;font-weight:400;margin:0;overflow:hidden;-webkit-text-size-adjust:100%}.ynRLnc{left:-9999px;position:absolute;top:-9999px}.L6cTce{display:none}.bltWBb{overflow-wrap:break-word;word-break:break-word}.hSRGPd{color:#1a73e8;cursor:pointer;font-weight:500;text-decoration:none}.Bz112c-W3lGp{height:16px;width:16px}.Bz112c-E3DyYd{height:20px;width:20px}.Bz112c-r9oPif{height:24px;width:24px}.Bz112c-u2z5K{height:36px;width:36px}.Bz112c-uaxL4e{border-radius:10px}.LgbsSe-Bz112c{display:block}.S9gUrf-YoZ4jf{border:none;margin:0;padding:0}.S9gUrf-YoZ4jf *{border:none;margin:0;padding:0}.fFW7wc-ibnC6b>.aZ2wEe>div{border-color:#4285f4}.P1ekSe-ZMv3u{transition:height .2s linear}.P1ekSe-ZMv3u>div:first-child{background-color:#1a73e8!important;transition:width .3s linear}.P1ekSe-ZMv3u>div:nth-child(2){background-image:linear-gradient(90deg,rgba(255,255,255,.7),rgba(255,255,255,.7)),linear-gradient(90deg,#1a73e8,#1a73e8)!important}.P1ekSe-ZMv3u>div:nth-child(3){background-image:linear-gradient(90deg,rgba(255,255,255,.7),rgba(255,255,255,.7)),linear-gradient(90deg,#1a73e8,#1a73e8)!important}.haAclf{display:inline-block}.nsm7Bb-HzV7m-LgbsSe{border-radius:4px;box-sizing:border-box;transition:background-color .218s,border-color .218s;-moz-user-select:none;-webkit-user-select:none;-ms-user-select:none;-webkit-appearance:none;background-color:#fff;background-image:none;border:1px solid #dadce0;color:#3c4043;cursor:pointer;font-family:Google Sans,arial,sans-serif;font-size:.875rem;height:40px;letter-spacing:.25px;outline:none;overflow:hidden;padding:0 12px;position:relative;text-align:center;vertical-align:middle;white-space:nowrap;width:auto}.nsm7Bb-HzV7m-LgbsSe.TzA9Ye-LgbsSe{font-size:14px}@media screen and (-ms-high-contrast:active){.nsm7Bb-HzV7m-LgbsSe{border:2px solid windowText;color:windowText}}@media screen and (preferes-contrast:more){.nsm7Bb-HzV7m-LgbsSe{color:#000}}.nsm7Bb-HzV7m-LgbsSe.pSzOP-SxQuSe{font-size:.875rem;height:32px;letter-spacing:.25px;padding:0 10px}.nsm7Bb-HzV7m-LgbsSe.pSzOP-SxQuSe.TzA9Ye-LgbsSe{font-size:14px}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe{font-size:.6875rem;height:20px;letter-spacing:.3px;padding:0 8px}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe.TzA9Ye-LgbsSe{font-size:11px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe{padding:0;width:40px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe.pSzOP-SxQuSe{width:32px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe.purZT-SxQuSe{width:20px}.nsm7Bb-HzV7m-LgbsSe.JGcpL-RbRzK{border-radius:20px}.nsm7Bb-HzV7m-LgbsSe.JGcpL-RbRzK.pSzOP-SxQuSe{border-radius:16px}.nsm7Bb-HzV7m-LgbsSe.JGcpL-RbRzK.purZT-SxQuSe{border-radius:10px}.nsm7Bb-HzV7m-LgbsSe.i5vt6e-to915-Ia7Qfc{border:1px solid #8e918f;background-color:#131314;color:#e3e3e3}.nsm7Bb-HzV7m-LgbsSe.MFS4be-Ia7Qfc{border:none;color:#fff}.nsm7Bb-HzV7m-LgbsSe.MFS4be-v3pZbf-Ia7Qfc{background-color:#1a73e8}.nsm7Bb-HzV7m-LgbsSe.MFS4be-JaPV2b-Ia7Qfc{background-color:#202124;color:#e8eaed}@media screen and (prefers-contrast:more){.nsm7Bb-HzV7m-LgbsSe.MFS4be-JaPV2b-Ia7Qfc{color:#fff}}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{height:18px;margin-right:8px;min-width:18px;width:18px}.nsm7Bb-HzV7m-LgbsSe.pSzOP-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{height:14px;min-width:14px;width:14px}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{height:10px;min-width:10px;width:10px}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-Bz112c{margin-left:8px;margin-right:-4px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{margin:0;padding:10px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe.pSzOP-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{padding:8px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe.purZT-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c{padding:4px}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-top-left-radius:3px;border-bottom-left-radius:3px;display:flex;justify-content:center;align-items:center;background-color:#fff;height:36px;margin-left:-10px;margin-right:12px;min-width:36px;width:36px}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf .nsm7Bb-HzV7m-LgbsSe-Bz112c,.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf .nsm7Bb-HzV7m-LgbsSe-Bz112c{margin:0;padding:0}.nsm7Bb-HzV7m-LgbsSe.pSzOP-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{height:28px;margin-left:-8px;margin-right:10px;min-width:28px;width:28px}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{height:16px;margin-left:-6px;margin-right:8px;min-width:16px;width:16px}.nsm7Bb-HzV7m-LgbsSe.Bz112c-LgbsSe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-radius:3px;margin-left:2px;margin-right:0;padding:0}.nsm7Bb-HzV7m-LgbsSe.JGcpL-RbRzK .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-radius:18px}.nsm7Bb-HzV7m-LgbsSe.pSzOP-SxQuSe.JGcpL-RbRzK .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-radius:14px}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe.JGcpL-RbRzK .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-radius:8px}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-bN97Pc-sM5MNb{display:flex;align-items:center;flex-direction:row;justify-content:space-between;flex-wrap:nowrap;height:100%;position:relative;width:100%}.nsm7Bb-HzV7m-LgbsSe .oXtfBe-l4eHX{justify-content:center}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-BPrWId{flex-grow:1;font-family:Google Sans,arial,sans-serif;font-weight:500;overflow:hidden;text-overflow:ellipsis;vertical-align:top}.nsm7Bb-HzV7m-LgbsSe.purZT-SxQuSe .nsm7Bb-HzV7m-LgbsSe-BPrWId{font-weight:300}.nsm7Bb-HzV7m-LgbsSe .oXtfBe-l4eHX .nsm7Bb-HzV7m-LgbsSe-BPrWId{flex-grow:0}.nsm7Bb-HzV7m-LgbsSe .nsm7Bb-HzV7m-LgbsSe-MJoBVe{transition:background-color .218s;bottom:0;left:0;position:absolute;right:0;top:0}.nsm7Bb-HzV7m-LgbsSe:focus,.nsm7Bb-HzV7m-LgbsSe:hover{box-shadow:none;border-color:rgb(210,227,252);outline:none}.nsm7Bb-HzV7m-LgbsSe:focus-within{outline:2px solid #00639b;border-color:transparent}.nsm7Bb-HzV7m-LgbsSe:hover .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(66,133,244,.08)}.nsm7Bb-HzV7m-LgbsSe:active .nsm7Bb-HzV7m-LgbsSe-MJoBVe,.nsm7Bb-HzV7m-LgbsSe:focus .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(66,133,244,.1)}.nsm7Bb-HzV7m-LgbsSe.i5vt6e-to915-Ia7Qfc:hover .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(255,255,255,.08)}.nsm7Bb-HzV7m-LgbsSe.i5vt6e-to915-Ia7Qfc:active .nsm7Bb-HzV7m-LgbsSe-MJoBVe,.nsm7Bb-HzV7m-LgbsSe.i5vt6e-to915-Ia7Qfc:focus .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(255,255,255,.12)}.nsm7Bb-HzV7m-LgbsSe.MFS4be-Ia7Qfc:hover .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(255,255,255,.24)}.nsm7Bb-HzV7m-LgbsSe.MFS4be-Ia7Qfc:active .nsm7Bb-HzV7m-LgbsSe-MJoBVe,.nsm7Bb-HzV7m-LgbsSe.MFS4be-Ia7Qfc:focus .nsm7Bb-HzV7m-LgbsSe-MJoBVe{background:rgba(255,255,255,.32)}.nsm7Bb-HzV7m-LgbsSe .n1UuX-DkfjY{border-radius:50%;display:flex;height:20px;margin-left:-4px;margin-right:8px;min-width:20px;width:20px}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId{font-family:Roboto;font-size:12px;text-align:left}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff .fmcmS,.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId .ssJRIf{overflow:hidden;text-overflow:ellipsis}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff{display:flex;align-items:center;color:#5f6368;fill:#5f6368;font-size:11px;font-weight:400}.nsm7Bb-HzV7m-LgbsSe.jVeSEe.i5vt6e-to915-Ia7Qfc .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff{color:#c4c7c5;fill:#c4c7c5}.nsm7Bb-HzV7m-LgbsSe.jVeSEe.MFS4be-Ia7Qfc .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff{color:#e8eaed;fill:#e8eaed}@media screen and (prefers-contrast:more){.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff,.nsm7Bb-HzV7m-LgbsSe.jVeSEe.MFS4be-Ia7Qfc .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff{color:#000;fill:#000}}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-BPrWId .K4efff .Bz112c{height:18px;margin:-3px -3px -3px 2px;min-width:18px;width:18px}.nsm7Bb-HzV7m-LgbsSe.jVeSEe .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-top-left-radius:0;border-bottom-left-radius:0;border-top-right-radius:3px;border-bottom-right-radius:3px;margin-left:12px;margin-right:-10px}.nsm7Bb-HzV7m-LgbsSe.jVeSEe.JGcpL-RbRzK .nsm7Bb-HzV7m-LgbsSe-Bz112c-haAclf{border-radius:18px}.L5Fo6c-sM5MNb{border:0;display:block;left:0;position:relative;top:0}.L5Fo6c-bF1uUb{border-radius:4px;bottom:0;cursor:pointer;left:0;position:absolute;right:0;top:0}.L5Fo6c-bF1uUb:focus{border:none;outline:none}sentinel{}</style></head>
  <body class="signed_in env_production notranslate" translate="no" data-theme-suffix="" data-checker-special-theme="">
      <input type="hidden" id="hbtn-slack-url" value="https://holberton-school-org.slack.com">
      <nav class="navbar navbar-default navbar-fixed-top topbar visible-xs">
  <div class="navbar-header">
    <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#navbar-mobile" aria-expanded="false">
      <span class="sr-only">Toggle navigation</span>
      <span class="icon-bar"></span>
      <span class="icon-bar"></span>
      <span class="icon-bar"></span>
    </button>

    <a class="navbar-brand" href="/">
      <div class="logo"></div>
</a>  </div>

  <div class="collapse navbar-collapse navigation" id="navbar-mobile">
    <ul class="nav navbar-nav">
      


      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Calendar">
        <a href="/calendar">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-calendar "></i>
          </div>
          <div class="visible-xs">Calendar</div>
</a>      </li>
    <li data-container="body" data-placement="right" data-toggle="tooltip" title="" id="sidebar-current-projects-item" data-original-title="Projects">
      <a href="/projects/current">
        <div class="icon">
          <i aria-hidden="true" class="fa fa-code-fork "></i>
        </div>
        <div class="visible-xs">Projects</div>
</a>    </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="My reports">
        <a href="/users/my_reports">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-sticky-note-o "></i>
          </div>
          <div class="visible-xs">My reports</div>
</a>      </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="QA Reviews I can make">
        <a href="/corrections/to_review">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-check "></i>
          </div>
          <div class="visible-xs">QA Reviews I can make</div>
</a>      </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Evaluation quizzes">
        <a href="/dashboards/my_current_evaluation_quizzes">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-question "></i>
          </div>
          <div class="visible-xs">Evaluation quizzes</div>
</a>      </li>

    <hr title="My resources">

    <li data-container="body" data-placement="right" data-toggle="tooltip" title="" id="sidebar-concepts-item" data-original-title="Concepts">
      <a href="/concepts">
        <div class="icon">
          <i aria-hidden="true" class="fa fa-file-text "></i>
        </div>
        <div class="visible-xs">Concepts</div>
</a>    </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" id="sidebar-dashboards-my-containers" data-original-title="Sandboxes">
        <a href="/user_sandboxes">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-terminal "></i>
          </div>
          <div class="visible-xs">Sandboxes</div>
</a>      </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Tools">
        <a href="/dashboards/my_tools">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-wrench "></i>
          </div>
          <div class="visible-xs">Tools</div>
</a>      </li>

      <hr title="My campus">

        <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Peers">
          <a href="/users/peers">
            <div class="icon">
              <i aria-hidden="true" class="fa fa-users "></i>
            </div>
            <div class="visible-xs">Peers</div>
</a>        </li>
        <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Captain's Logs">
          <a href="/dashboards/my_captain_log">
            <div class="icon">
              <i aria-hidden="true" class="fa fa-book "></i>
            </div>
            <div class="visible-xs">Captain's Logs</div>
</a>        </li>
        <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Officers">
          <a href="/dashboards/my_officers">
            <div class="icon">
              <i aria-hidden="true" class="fa fa-building "></i>
            </div>
            <div class="visible-xs">Officers</div>
</a>        </li>
        <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Speakers of the Day">
          <a href="/dashboards/my_speakers_of_the_day">
            <div class="icon">
              <i aria-hidden="true" class="fa fa-microphone "></i>
            </div>
            <div class="visible-xs">Speakers of the Day</div>
</a>        </li>


<hr class="visible-xs">

<li>
    <div data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Discord">
      <a href="/auth/discord">
        <div class="image discord">
          <div class="inner"></div>
        </div>
        <div class="visible-xs">Discord</div>
</a>    </div>

    <div data-container="body" data-placement="right" data-toggle="modal" data-target="#search-modal" title="Search">
      <a href="#">
          <div class="icon" data-toggle="tooltip" data-placement="right" data-container="body" title="" data-original-title="Search">
            <i aria-hidden="true" class="fa fa-search "></i>
          </div>
        <div class="visible-xs">Search</div>
</a>    </div>


    <div id="dark-mode-toggle" data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Dark mode">
      <a href="#" onclick="event.preventDefault(); toggleDarkMode(); return false;">
        <div class="icon" id="dark-mode-icon">
          <i aria-hidden="true" class="fa fa-moon-o"></i>
        </div>
        <div class="visible-xs">Dark mode</div>
      </a>
    </div>


    <div data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="My Profile">
      <a href="/users/my_profile">
          <div class="image ">
            <div class="inner" style="background-image: url('https://s3.eu-west-3.amazonaws.com/hbtn.intranet/users/photos/000/014/651/thumb/20260606_150305_square.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&amp;X-Amz-Credential=AKIA4MYA5JM5DUTZGMZG%2F20261217%2Feu-west-3%2Fs3%2Faws4_request&amp;X-Amz-Date=20261217T081134Z&amp;X-Amz-Expires=600&amp;X-Amz-SignedHeaders=host&amp;X-Amz-Signature=0aff78ac338f66494d38cd32106ecb3955f164c7f1e458573321d0e7c412831d')"></div>
          </div>

        <div class="visible-xs">My Profile</div>
</a>    </div>
</li>


    </ul>
  </div>
</nav>

      <div class="hidden-xs navigation sidebar">
  <a class="logo-container" id="logo-container" data-container="body" data-placement="right" data-toggle="tooltip" title="" href="/" data-original-title="Home">
    <div class="logo"></div>
</a>
  <ul>
    


      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Calendar">
        <a href="/calendar">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-calendar "></i>
          </div>
          <div class="visible-xs">Calendar</div>
</a>      </li>
    <li data-container="body" data-placement="right" data-toggle="tooltip" title="" id="sidebar-current-projects-item" data-original-title="Projects">
      <a href="/projects/current">
        <div class="icon">
          <i aria-hidden="true" class="fa fa-code-fork "></i>
        </div>
        <div class="visible-xs">Projects</div>
</a>    </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="My reports">
        <a href="/users/my_reports">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-sticky-note-o "></i>
          </div>
          <div class="visible-xs">My reports</div>
</a>      </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="QA Reviews I can make">
        <a href="/corrections/to_review">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-check "></i>
          </div>
          <div class="visible-xs">QA Reviews I can make</div>
</a>      </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Evaluation quizzes">
        <a href="/dashboards/my_current_evaluation_quizzes">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-question "></i>
          </div>
          <div class="visible-xs">Evaluation quizzes</div>
</a>      </li>

    <hr title="My resources">

    <li data-container="body" data-placement="right" data-toggle="tooltip" title="" id="sidebar-concepts-item" data-original-title="Concepts">
      <a href="/concepts">
        <div class="icon">
          <i aria-hidden="true" class="fa fa-file-text "></i>
        </div>
        <div class="visible-xs">Concepts</div>
</a>    </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" id="sidebar-dashboards-my-containers" data-original-title="Sandboxes">
        <a href="/user_sandboxes">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-terminal "></i>
          </div>
          <div class="visible-xs">Sandboxes</div>
</a>      </li>
      <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Tools">
        <a href="/dashboards/my_tools">
          <div class="icon">
            <i aria-hidden="true" class="fa fa-wrench "></i>
          </div>
          <div class="visible-xs">Tools</div>
</a>      </li>

      <hr title="My campus">

        <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Peers">
          <a href="/users/peers">
            <div class="icon">
              <i aria-hidden="true" class="fa fa-users "></i>
            </div>
            <div class="visible-xs">Peers</div>
</a>        </li>
        <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Captain's Logs">
          <a href="/dashboards/my_captain_log">
            <div class="icon">
              <i aria-hidden="true" class="fa fa-book "></i>
            </div>
            <div class="visible-xs">Captain's Logs</div>
</a>        </li>
        <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Officers">
          <a href="/dashboards/my_officers">
            <div class="icon">
              <i aria-hidden="true" class="fa fa-building "></i>
            </div>
            <div class="visible-xs">Officers</div>
</a>        </li>
        <li data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Speakers of the Day">
          <a href="/dashboards/my_speakers_of_the_day">
            <div class="icon">
              <i aria-hidden="true" class="fa fa-microphone "></i>
            </div>
            <div class="visible-xs">Speakers of the Day</div>
</a>        </li>


<hr class="visible-xs">

<li>
    <div data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Discord">
      <a href="/auth/discord">
        <div class="image discord">
          <div class="inner"></div>
        </div>
        <div class="visible-xs">Discord</div>
</a>    </div>

    <div data-container="body" data-placement="right" data-toggle="modal" data-target="#search-modal" title="Search">
      <a href="#">
          <div class="icon" data-toggle="tooltip" data-placement="right" data-container="body" title="" data-original-title="Search">
            <i aria-hidden="true" class="fa fa-search "></i>
          </div>
        <div class="visible-xs">Search</div>
</a>    </div>


    <div id="dark-mode-toggle" data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="Dark mode">
      <a href="#" onclick="event.preventDefault(); toggleDarkMode(); return false;">
        <div class="icon" id="dark-mode-icon">
          <i aria-hidden="true" class="fa fa-moon-o "></i>
        </div>
        <div class="visible-xs">Dark mode</div>
      </a>
    </div>


    <div data-container="body" data-placement="right" data-toggle="tooltip" title="" data-original-title="My Profile">
      <a href="/users/my_profile">
          <div class="image ">
            <div class="inner" style="background-image: url('https://s3.eu-west-3.amazonaws.com/hbtn.intranet/users/photos/000/014/651/thumb/20260606_150305_square.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&amp;X-Amz-Credential=AKIA4MYA5JM5DUTZGMZG%2F20261217%2Feu-west-3%2Fs3%2Faws4_request&amp;X-Amz-Date=20261217T081134Z&amp;X-Amz-Expires=600&amp;X-Amz-SignedHeaders=host&amp;X-Amz-Signature=0aff78ac338f66494d38cd32106ecb3955f164c7f1e458573321d0e7c412831d')"></div>
          </div>

        <div class="visible-xs">My Profile</div>
</a>    </div>
</li>


  </ul>
</div>

    <main>
      <div id="layout-bars">
        
        
        
      </div>
      <article class="">
        

<div class="project row container-max" id="project-show-container" data-integrity-initialized="1">


    <div class="sm-gap">
    <div data-react-class="projects/ProjectHeader" data-react-props="{&quot;metadata&quot;:{&quot;level&quot;:&quot;Novice&quot;,&quot;author&quot;:&quot;Javier Valenzani&quot;,&quot;weight&quot;:1,&quot;migrated_to_sasheck&quot;:true,&quot;team&quot;:{&quot;in_team_of&quot;:4},&quot;correction&quot;:{&quot;released&quot;:true,&quot;requires_manual_correction&quot;:true}},&quot;project&quot;:{&quot;completion&quot;:0.0,&quot;id&quot;:3391,&quot;index&quot;:0,&quot;isAccessible&quot;:true,&quot;isOptional&quot;:false,&quot;imagePath&quot;:&quot;/assets/pathway/001_color-bb105595db22648e67fe1bf13ccc170165764f9c481034cdfd49dbb416af34af.png&quot;,&quot;name&quot;:&quot;Portfolio Project - Technical Documentation (Stage 3)&quot;,&quot;score&quot;:{&quot;mandatory&quot;:null,&quot;optional&quot;:null},&quot;tasksCount&quot;:0,&quot;correctionType&quot;:&quot;only_manual&quot;},&quot;showMetadata&quot;:true,&quot;slackLink&quot;:null,&quot;tags&quot;:[],&quot;videoRoomLink&quot;:null}" data-react-cache-id="projects/ProjectHeader-0"><div class="panel panel-tile project-header"><div class="panel-body" style="align-items: center; display: flex;"><div class="pathway" style="padding: 16px;"><div class="project-circle project-circle-on-tile" style="border-radius: 100%; height: 150px; margin: auto; padding: 5px; width: 150px;"><div data-test-id="CircularProgressbarWithChildren"><div style="position: relative; width: 100%; height: 100%;"><svg class="CircularProgressbar " viewBox="0 0 100 100" data-test-id="CircularProgressbar" style="height: 140px; vertical-align: middle; width: 140px;"><path class="CircularProgressbar-trail" d="
      M 50,50
      m 0,-48.5
      a 48.5,48.5 0 1 1 0,97
      a 48.5,48.5 0 1 1 0,-97
    " stroke-width="3" fill-opacity="0" style="stroke-dasharray: 304.734px, 304.734px; stroke-dashoffset: 0px;"></path><path class="CircularProgressbar-path" d="
      M 50,50
      m 0,-48.5
      a 48.5,48.5 0 1 1 0,97
      a 48.5,48.5 0 1 1 0,-97
    " stroke-width="3" fill-opacity="0" style="stroke-dasharray: 304.734px, 304.734px; stroke-dashoffset: 304.734px;"></path></svg><div data-test-id="CircularProgressbarWithChildren__children" style="position: absolute; width: 100%; height: 100%; margin-top: -100%; display: flex; flex-direction: column; justify-content: center; align-items: center;"><div class="position-relative"><div class="align-items-center d-flex justify-content-center project-circle-body active" style="border-radius: 100%; height: 124px; width: 124px;"><img alt="Project badge" src="/assets/pathway/001_color-bb105595db22648e67fe1bf13ccc170165764f9c481034cdfd49dbb416af34af.png" width="60%"></div><div class="p-1 position-absolute project-circle-score text-center" style="border-radius: 10px; width: auto; max-width: 100%; min-width: 120px; left: 50%; transform: translateX(-50%);"><span data-container="body" data-html="false" data-placement="auto top" data-toggle="tooltip" title="" data-original-title="Score Mandatory Tasks"><span class="d-block">0%</span></span></div></div></div></div></div></div></div><div class="project-info" style="flex-basis: 100%; margin: 16px;"><h1 style="margin: 0px;">Portfolio Project - Technical Documentation (Stage 3)</h1><ul class="list-group metadata" id="project-metadata"><li class="list-group-item"><i aria-hidden="true" class="fa fa-level-up fa-fw"></i> Novice</li><li class="list-group-item"><i aria-hidden="true" class="fa fa-user fa-fw"></i> By: Javier Valenzani</li><li class="list-group-item"><i aria-hidden="true" class="fa fa-cog fa-fw"></i> Weight: 1</li><li class="list-group-item"><i aria-hidden="true" class="fa fa-users fa-fw"></i> Project to be done in teams of 4 people 4 to</li><li class="list-group-item"><i aria-hidden="true" class="fa fa-check-square fa-fw"></i> <strong>Manual QA review must be done</strong> (request it when you are done with the project)</li></ul></div></div></div></div>
  </div>


    

  <div id="project_id" class="d-none" data-project-id="3391"></div>


    <div>
      <div class="tab-content mt-4">
        <div role="tabpanel" class="tab-pane active" id="description">
          <div class="panel panel-default position-relative" id="project-description">
  <div class="panel-body text-justify">
    <div class="project-description-markdown" data-markdown="true" data-markdown-converted="true"><script type="application/json" class="project-markdown-data">"### **Stage 3: Technical Documentation**\r\n\r\n#### **Objectives**\r\n- Translate project objectives and requirements into a detailed technical plan.  \r\n- Define user stories and mockups to clarify functionality where applicable.  \r\n- Design and document architecture, components, classes, database structures, or collections as applicable.  \r\n- Create high-level sequence diagrams illustrating interactions between components or services.  \r\n- Specify external services (APIs) and define internal API endpoints with input and output formats.  \r\n- Plan source control management (SCM) and quality assurance (QA) strategies for code lifecycle and testing.  \r\n- Justify all technical decisions based on functional or non-functional requirements, constraints, or expert recommendations.  \r\n\r\n---\r\n\r\n#### **Importance of Stage 3**\r\nThis stage ensures that the team creates a comprehensive blueprint for building the MVP. By planning technical aspects, source control, and quality assurance in advance, the team reduces risks, improves clarity, and enhances the development process. The documentation also aligns all stakeholders on the project’s technical direction.  \r\n\r\n---\r\n\r\n### **Tasks for Stage 3**\r\n\r\n- Define User Stories and Mockups\r\n- Design System Architecture\r\n- Define Components, Classes, and Database Design\r\n- Create High-Level Sequence Diagrams\r\n- Document External and Internal APIs\r\n- Plan SCM and QA Strategies\r\n\r\n---\r\n\r\n### **Deliverable: Technical Documentation**  \r\nThe final document should include:  \r\n1. **User Stories and Mockups**: Prioritized stories and mockups if applicable.  \r\n2. **System Architecture**: High-level diagram.  \r\n3. **Components, Classes, and Database Design**: ER diagram, database schema, or collection structure.  \r\n4. **Sequence Diagrams**: Illustrating key interactions.  \r\n5. **API Specifications**: External APIs and internal API endpoints.  \r\n6. **SCM and QA Plans**: Strategies for source control and testing.  \r\n7. **Technical Justifications**: Rationales for chosen technologies and designs.  \r\n\r\n---\r\n\r\n### **Tips for Success**\r\n- **Adapt to the MVP**: Include only what is relevant to your project (e.g., skip mockups if no UI is involved).  \r\n- **Collaborate Actively**: Assign team members specific tasks, but ensure all documentation is reviewed collectively.  \r\n- **Keep it Clear and Simple**: Avoid overcomplicating diagrams or descriptions.  "</script><div class="project-description-content" data-markdown-converted="true"><h3 id="stage3technicaldocumentation"><strong>Stage 3: Technical Documentation</strong></h3>
<h4 id="objectives"><strong>Objectives</strong></h4>
<ul>
<li>Translate project objectives and requirements into a detailed technical plan.  </li>
<li>Define user stories and mockups to clarify functionality where applicable.  </li>
<li>Design and document architecture, components, classes, database structures, or collections as applicable.  </li>
<li>Create high-level sequence diagrams illustrating interactions between components or services.  </li>
<li>Specify external services (APIs) and define internal API endpoints with input and output formats.  </li>
<li>Plan source control management (SCM) and quality assurance (QA) strategies for code lifecycle and testing.  </li>
<li>Justify all technical decisions based on functional or non-functional requirements, constraints, or expert recommendations.  </li>
</ul>
<hr>
<h4 id="importanceofstage3"><strong>Importance of Stage 3</strong></h4>
<p>This stage ensures that the team creates a comprehensive blueprint for building the MVP. By planning technical aspects, source control, and quality assurance in advance, the team reduces risks, improves clarity, and enhances the development process. The documentation also aligns all stakeholders on the project’s technical direction.  </p>
<hr>
<h3 id="tasksforstage3"><strong>Tasks for Stage 3</strong></h3>
<ul>
<li>Define User Stories and Mockups</li>
<li>Design System Architecture</li>
<li>Define Components, Classes, and Database Design</li>
<li>Create High-Level Sequence Diagrams</li>
<li>Document External and Internal APIs</li>
<li>Plan SCM and QA Strategies</li>
</ul>
<hr>
<h3 id="deliverabletechnicaldocumentation"><strong>Deliverable: Technical Documentation</strong></h3>
<p>The final document should include:  </p>
<ol>
<li><strong>User Stories and Mockups</strong>: Prioritized stories and mockups if applicable.  </li>
<li><strong>System Architecture</strong>: High-level diagram.  </li>
<li><strong>Components, Classes, and Database Design</strong>: ER diagram, database schema, or collection structure.  </li>
<li><strong>Sequence Diagrams</strong>: Illustrating key interactions.  </li>
<li><strong>API Specifications</strong>: External APIs and internal API endpoints.  </li>
<li><strong>SCM and QA Plans</strong>: Strategies for source control and testing.  </li>
<li><strong>Technical Justifications</strong>: Rationales for chosen technologies and designs.  </li>
</ol>
<hr>
<h3 id="tipsforsuccess"><strong>Tips for Success</strong></h3>
<ul>
<li><strong>Adapt to the MVP</strong>: Include only what is relevant to your project (e.g., skip mockups if no UI is involved).  </li>
<li><strong>Collaborate Actively</strong>: Assign team members specific tasks, but ensure all documentation is reviewed collectively.  </li>
<li><strong>Keep it Clear and Simple</strong>: Avoid overcomplicating diagrams or descriptions.</li>
</ul></div></div>
  </div>
</div>
        </div>
      </div>
    </div>

          
  <div class="d-flex justify-content-between align-items-center gap flex-wrap" id="task-heading-row" style="margin-bottom: 1rem;">
    <h2 id="task-container" class="mt-0 mb-0">Tasks</h2>
        <div class="report-issue-tasks-heading" style="flex-shrink: 0; margin-left: auto;">
      <button type="button" class="btn btn-default btn-sm" data-toggle="modal" data-target="#report-issue-modal">
        <i class="glyphicon glyphicon-send" aria-hidden="true"></i>
        Report an issue
      </button>
    </div>

  <div class="modal fade" id="report-issue-modal" tabindex="-1" role="dialog" aria-labelledby="report-issue-title">
    <div class="modal-dialog" role="document">
      <div class="modal-content">
        <form action="/projects/3391/issue_reports" accept-charset="UTF-8" method="post"><input type="hidden" name="authenticity_token" value="-OopP62KXJHOFZ8YAEz4apCxjyN-lYgPT5nvKchgfMnzbWwxu8Nu5KCFLMTz0tMYWjKBuRtakq1jUQjrwv5L8w" autocomplete="off">
          <div class="modal-header">
            <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">×</span></button>
            <h4 class="modal-title" id="report-issue-title">Report an issue</h4>
          </div>
          <div class="modal-body">
            <p class="text-muted">Your message is sent to the academic team. Please be specific so we can fix it quickly.</p>
            <div class="form-group">
              <label for="issue_task_id">Related task (optional)</label>
              <input type="hidden" name="task_index" id="issue_task_index" value="" autocomplete="off">
              <select name="task_id" id="issue_task_id" class="form-control">
                <option value="">Not specific to one task</option>
                  <option value="33278" data-task-index="0">Define User Stories and Mockups</option>
                  <option value="33279" data-task-index="1">Design System Architecture</option>
                  <option value="33280" data-task-index="2">Define Components, Classes, and Database Design</option>
                  <option value="33281" data-task-index="3">Create High-Level Sequence Diagrams</option>
                  <option value="33282" data-task-index="4">Document External and Internal APIs</option>
                  <option value="33283" data-task-index="5">Plan SCM and QA Strategies</option>
                  <option value="33284" data-task-index="6">Deliverable: Technical Documentation</option>
              </select>
              <script>
                (function () {
                  var sel = document.getElementById('issue_task_id');
                  var hid = document.getElementById('issue_task_index');
                  if (!sel || !hid) return;
                  function sync() {
                    var opt = sel.options[sel.selectedIndex];
                    hid.value = opt && opt.getAttribute('data-task-index') != null ? opt.getAttribute('data-task-index') : '';
                  }
                  sel.addEventListener('change', sync);
                  sync();
                })();
              </script>
            </div>
            <div class="form-group">
              <label for="issue_category">What kind of problem is it?</label>
              <select name="category" id="issue_category" class="form-control" required="">
                <option value="">Choose a category…</option>
                  <option value="resources">Problem with resources / links</option>
                  <option value="content">Problem with content / instructions</option>
                  <option value="checker">Problem with the checker</option>
                  <option value="other">Other</option>
              </select>
            </div>
            <div class="form-group">
              <label for="issue_message">Describe the issue</label>
              <textarea name="message" id="issue_message" class="form-control" rows="5" required="" maxlength="10000" placeholder="What went wrong? Which task, link, or checker output (if applicable)?"></textarea>
            </div>
          </div>
          <div class="modal-footer">
            <button type="button" class="btn btn-default" data-dismiss="modal">Cancel</button>
            <button type="submit" class="btn btn-primary">Send report</button>
          </div>
</form>      </div>
    </div>
  </div>

  </div>

  <div class="col-sm-12 col-md-12 col-lg-8 xol-xl-9" data-current-task-index="0" data-total-tasks="7">
    <!-- All Tasks Display (initially hidden, shown one at a time via JS) -->
      <div class="task-container" data-role="task33278" data-position="1" id="task-num-0" style="display: block;">
        <div class="panel panel-default task-card " id="task-33278">
  <span id="user_id" data-id="14651"></span>

  <div class="panel-heading panel-heading-actions">
    <h3 class="panel-title" style="display: flex; align-items: center; justify-content: space-between; width: 100%;">
      <span>0. Define User Stories and Mockups</span>
      <div style="display: flex; align-items: center; gap: 10px;">
          <button class="btn btn-link task-help-icon" data-task-id="33278" data-batch-id="1470" data-toggle="modal" data-target="#task-33278-users-done-modal" data-placement="left" title="Help - Who has already finished the task" style="padding: 0; color: #666; text-decoration: none; font-size: inherit; vertical-align: baseline;">
            <i class="fa fa-users" style="font-size: inherit;"></i>
          </button>
      </div>
    </h3>
  </div>

  <div class="panel-body">
    <span id="user_id" data-id="14651"></span>

    <!-- Progress vs Score -->

    <!-- Task Body -->
    <div class="task-description-markdown" data-markdown="true" data-markdown-converted="true"><script type="application/json" class="task-markdown-data">"**Purpose**: To identify and prioritize the functionalities of the MVP from the user’s perspective and visualize its interface when applicable.  \r\n\r\n**Instructions**:  \r\n\r\n- Write **User Stories** using the format:  \r\n\t- “As a [user type], I want to [perform an action], so that [achieve a goal].”  \r\n\t- Prioritize stories using MoSCoW (Must Have, Should Have, Could Have, Won’t Have).  \r\n- If the MVP includes a user interface, create **mockups** for the main screens using tools like Figma, Balsamiq, or Adobe XD.  \r\n- For API-only projects, mockups are not necessary. Instead, focus on defining clear User Stories and API interactions.  \r\n\r\n**Example**:  \r\n**User Story**:  \r\n\r\n- As a **user**, I want to **receive real-time notifications for completed tasks**, so that I can **track my productivity effectively**.  \r\n  **Mockup**: Create wireframes showing the notifications dashboard (if applicable).  \r\n\r\n**Deliverable Section**: \r\n\r\n- List of prioritized User Stories.  \r\n- Mockups for main screens (if applicable).  \r\n\r\n**Resources**: \r\n\r\nGeneral Guides:\r\n\r\n- [Guide to Writing User Stories](/rltoken/b9emWxYTts0DcBIn14TFwA)  \r\n- [Wireframe vs. mock-up: what’s the difference?](/rltoken/i3Bl0lVHgbPoeTy2Cp-Urg) \r\n\r\nFigma:\r\n\r\n- [world's shortest Figma course](/rltoken/rpTqh0WwmwbpwDDgfadSqA)\r\n- [Figma tutorial for Beginners: Complete Website from Start to Finish](/rltoken/A_FsMLDldsJt2IWsJkGQlw)\r\n- [UI / UX Design Tutorial – Wireframe, Mockup \u0026 Design in Figma](/rltoken/w9Q70P1Narwg9DnWfkKgAQ)"</script><div class="task-description-content" data-markdown-converted="true"><p><strong>Purpose</strong>: To identify and prioritize the functionalities of the MVP from the user’s perspective and visualize its interface when applicable.  </p>
<p><strong>Instructions</strong>:  </p>
<ul>
<li>Write <strong>User Stories</strong> using the format:<br><ul>
<li>“As a [user type], I want to [perform an action], so that [achieve a goal].”  </li>
<li>Prioritize stories using MoSCoW (Must Have, Should Have, Could Have, Won’t Have).  </li></ul></li>
<li>If the MVP includes a user interface, create <strong>mockups</strong> for the main screens using tools like Figma, Balsamiq, or Adobe XD.  </li>
<li>For API-only projects, mockups are not necessary. Instead, focus on defining clear User Stories and API interactions.  </li>
</ul>
<p><strong>Example</strong>:<br>
<strong>User Story</strong>:  </p>
<ul>
<li>As a <strong>user</strong>, I want to <strong>receive real-time notifications for completed tasks</strong>, so that I can <strong>track my productivity effectively</strong>.<br>
<strong>Mockup</strong>: Create wireframes showing the notifications dashboard (if applicable).  </li>
</ul>
<p><strong>Deliverable Section</strong>: </p>
<ul>
<li>List of prioritized User Stories.  </li>
<li>Mockups for main screens (if applicable).  </li>
</ul>
<p><strong>Resources</strong>: </p>
<p>General Guides:</p>
<ul>
<li><a href="/rltoken/b9emWxYTts0DcBIn14TFwA" target="_blank" rel="noopener noreferrer">Guide to Writing User Stories</a>  </li>
<li><a href="/rltoken/i3Bl0lVHgbPoeTy2Cp-Urg" target="_blank" rel="noopener noreferrer">Wireframe vs. mock-up: what’s the difference?</a> </li>
</ul>
<p>Figma:</p>
<ul>
<li><a href="/rltoken/rpTqh0WwmwbpwDDgfadSqA" target="_blank" rel="noopener noreferrer">world's shortest Figma course</a></li>
<li><a href="/rltoken/A_FsMLDldsJt2IWsJkGQlw" target="_blank" rel="noopener noreferrer">Figma tutorial for Beginners: Complete Website from Start to Finish</a></li>
<li><a href="/rltoken/w9Q70P1Narwg9DnWfkKgAQ" target="_blank" rel="noopener noreferrer">UI / UX Design Tutorial – Wireframe, Mockup &amp; Design in Figma</a></li>
</ul></div></div>

    <!-- Technical information (Repo) - inside task description -->
  </div>

  


  <!-- Score container - full width at the end (only when task has online checks) -->

  <!-- My Answer block - just above buttons -->

  <!-- Buttons block - separate block just under task description -->
      <div class="task-buttons-block">
        



  <div class="run-correction-button-wrapper ">
      <div class="task-no-checks-message alert alert-info text-center">
        <i class="fa fa-info-circle" aria-hidden="true"></i> This task has no automated checks. Complete the work described above and go to the next task when you are finished.
      </div>

    
  </div>

<div style="display: flex; align-items: flex-start; gap: 8px; flex-wrap: wrap;">



</div>

      </div>

  <div class="list-group">
    <!-- Task URLs -->

    <!-- Task Files -->



    <!-- Self-paced manual review -->

    <!-- Self validation checks -->

    <!-- Inline review your work section for students -->
  </div>

  <!-- Panel footer - Controls -->
  <div class="panel-footer task-result-footer" id="task-33278-result-footer" style="display: none;">
      
      
        <div class="modal fade users-done-modal" id="task-33278-users-done-modal" data-task-id="33278" data-batch-id="1470">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">×</span></button>
        <h4 class="modal-title">Students who are done with "0. Define User Stories and Mockups"</h4>
      </div>
      <div class="modal-body">
        <div class="list-group">
        </div>
        <div class="spinner" style="display: none;">
          <div class="bounce1"></div>
          <div class="bounce2"></div>
          <div class="bounce3"></div>
        </div>
        <div class="error"></div>
      </div>
    </div>
  </div>
</div>



  </div>

</div>

      </div>
      <div class="task-container" data-role="task33279" data-position="2" id="task-num-1" style="display: none;">
        <div class="panel panel-default task-card " id="task-33279">
  <span id="user_id" data-id="14651"></span>

  <div class="panel-heading panel-heading-actions">
    <h3 class="panel-title" style="display: flex; align-items: center; justify-content: space-between; width: 100%;">
      <span>1. Design System Architecture</span>
      <div style="display: flex; align-items: center; gap: 10px;">
          <button class="btn btn-link task-help-icon" data-task-id="33279" data-batch-id="1470" data-toggle="modal" data-target="#task-33279-users-done-modal" data-placement="left" title="Help - Who has already finished the task" style="padding: 0; color: #666; text-decoration: none; font-size: inherit; vertical-align: baseline;">
            <i class="fa fa-users" style="font-size: inherit;"></i>
          </button>
      </div>
    </h3>
  </div>

  <div class="panel-body">
    <span id="user_id" data-id="14651"></span>

    <!-- Progress vs Score -->

    <!-- Task Body -->
    <div class="task-description-markdown" data-markdown="true" data-markdown-converted="true"><script type="application/json" class="task-markdown-data">"**Purpose**: To define how the MVP components interact and ensure scalability and efficiency.  \r\n\r\n**Instructions**:\r\n\r\n- Create a high-level **architecture diagram** showing components such as front-end, back-end, databases, and external services.  \r\n- Specify how data flows between components using arrows and annotations.  \r\n\r\n**Example**:  \r\nA web application architecture may include:  \r\n\r\n- Front-end: React.  \r\n- Back-end: Node.js and Express.  \r\n- Database: MongoDB or PostgreSQL.  \r\n- External APIs: OpenWeatherMap for weather data.  \r\n\r\n**Deliverable Section**:  \r\n\r\n- Diagram illustrating the architecture and data flow.  \r\n\r\n**Resources**: \r\n\r\n- [Architecture of a System](/rltoken/DhA_T8kW3aXTPxdLOywqDQ)  \r\n- [System Architecture – Detailed Explanation](/rltoken/-P3XWAVx5xI-DtRH4fZkdg)"</script><div class="task-description-content" data-markdown-converted="true"><p><strong>Purpose</strong>: To define how the MVP components interact and ensure scalability and efficiency.  </p>
<p><strong>Instructions</strong>:</p>
<ul>
<li>Create a high-level <strong>architecture diagram</strong> showing components such as front-end, back-end, databases, and external services.  </li>
<li>Specify how data flows between components using arrows and annotations.  </li>
</ul>
<p><strong>Example</strong>:<br>
A web application architecture may include:  </p>
<ul>
<li>Front-end: React.  </li>
<li>Back-end: Node.js and Express.  </li>
<li>Database: MongoDB or PostgreSQL.  </li>
<li>External APIs: OpenWeatherMap for weather data.  </li>
</ul>
<p><strong>Deliverable Section</strong>:  </p>
<ul>
<li>Diagram illustrating the architecture and data flow.  </li>
</ul>
<p><strong>Resources</strong>: </p>
<ul>
<li><a href="/rltoken/DhA_T8kW3aXTPxdLOywqDQ" target="_blank" rel="noopener noreferrer">Architecture of a System</a>  </li>
<li><a href="/rltoken/-P3XWAVx5xI-DtRH4fZkdg" target="_blank" rel="noopener noreferrer">System Architecture – Detailed Explanation</a></li>
</ul></div></div>

    <!-- Technical information (Repo) - inside task description -->
  </div>

  


  <!-- Score container - full width at the end (only when task has online checks) -->

  <!-- My Answer block - just above buttons -->

  <!-- Buttons block - separate block just under task description -->
      <div class="task-buttons-block">
        



  <div class="run-correction-button-wrapper ">
      <div class="task-no-checks-message alert alert-info text-center">
        <i class="fa fa-info-circle" aria-hidden="true"></i> This task has no automated checks. Complete the work described above and go to the next task when you are finished.
      </div>

    
  </div>

<div style="display: flex; align-items: flex-start; gap: 8px; flex-wrap: wrap;">



</div>

      </div>

  <div class="list-group">
    <!-- Task URLs -->

    <!-- Task Files -->



    <!-- Self-paced manual review -->

    <!-- Self validation checks -->

    <!-- Inline review your work section for students -->
  </div>

  <!-- Panel footer - Controls -->
  <div class="panel-footer task-result-footer" id="task-33279-result-footer" style="display: none;">
      
      
        <div class="modal fade users-done-modal" id="task-33279-users-done-modal" data-task-id="33279" data-batch-id="1470">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">×</span></button>
        <h4 class="modal-title">Students who are done with "1. Design System Architecture"</h4>
      </div>
      <div class="modal-body">
        <div class="list-group">
        </div>
        <div class="spinner" style="display: none;">
          <div class="bounce1"></div>
          <div class="bounce2"></div>
          <div class="bounce3"></div>
        </div>
        <div class="error"></div>
      </div>
    </div>
  </div>
</div>



  </div>

</div>

      </div>
      <div class="task-container" data-role="task33280" data-position="3" id="task-num-2" style="display: none;">
        <div class="panel panel-default task-card " id="task-33280">
  <span id="user_id" data-id="14651"></span>

  <div class="panel-heading panel-heading-actions">
    <h3 class="panel-title" style="display: flex; align-items: center; justify-content: space-between; width: 100%;">
      <span>2. Define Components, Classes, and Database Design</span>
      <div style="display: flex; align-items: center; gap: 10px;">
          <button class="btn btn-link task-help-icon" data-task-id="33280" data-batch-id="1470" data-toggle="modal" data-target="#task-33280-users-done-modal" data-placement="left" title="Help - Who has already finished the task" style="padding: 0; color: #666; text-decoration: none; font-size: inherit; vertical-align: baseline;">
            <i class="fa fa-users" style="font-size: inherit;"></i>
          </button>
      </div>
    </h3>
  </div>

  <div class="panel-body">
    <span id="user_id" data-id="14651"></span>

    <!-- Progress vs Score -->

    <!-- Task Body -->
    <div class="task-description-markdown" data-markdown="true" data-markdown-converted="true"><script type="application/json" class="task-markdown-data">"**Purpose**: To detail the internal structure of the system components.  \r\n\r\n**Instructions**: \r\n\r\n- For the back-end: List and define key **classes** with their attributes and methods.  \r\n- For the database:  \r\n\t- If using a **relational database**, create an ER diagram or schema showing tables, attributes, and relationships.  \r\n\t- If using a **document-oriented database** (e.g., MongoDB), define **collections** and the structure of stored documents. Specify mandatory fields and optional fields.  \r\n- For the front-end: Outline main UI components and their interactions.  \r\n\r\n**Example**:  \r\n\r\n**Relational Database**:  \r\n\r\n- `expense` table with columns for `id`, `amount`, `category_id`, `date`.  \r\n\r\n**Document-Oriented Database**:  \r\nCollection: `expenses`  \r\n\r\n- Document: `{ \"id\": 1, \"amount\": 100, \"category\": \"Food\", \"date\": \"2024-01-01\" }`  \r\n\r\n**Deliverable Section**:  \r\n\r\n- Component/Class descriptions.  \r\n- ER diagram, database schema, or collection structure.  \r\n\r\n**Resources**:  \r\n\r\n- [Guide to UML Class Diagrams](/rltoken/Th_zlYd_jwKjQ6Syql8lBQ)  \r\n- [How to Design a Database For MVP?](/rltoken/Feuf-H8IVy6czGEHIdv_Lw)  \r\n- [Entity Relationship Diagram (ERD) Tutorial - Part 1](/rltoken/6MpAxtOVM5kfNf2emy7CDA)\r\n- [Entity Relationship Diagram (ERD) Tutorial - Part 2](/rltoken/4HVW9ogLuHR2AKq5fClCvQ)"</script><div class="task-description-content" data-markdown-converted="true"><p><strong>Purpose</strong>: To detail the internal structure of the system components.  </p>
<p><strong>Instructions</strong>: </p>
<ul>
<li>For the back-end: List and define key <strong>classes</strong> with their attributes and methods.  </li>
<li>For the database:<br><ul>
<li>If using a <strong>relational database</strong>, create an ER diagram or schema showing tables, attributes, and relationships.  </li>
<li>If using a <strong>document-oriented database</strong> (e.g., MongoDB), define <strong>collections</strong> and the structure of stored documents. Specify mandatory fields and optional fields.  </li></ul></li>
<li>For the front-end: Outline main UI components and their interactions.  </li>
</ul>
<p><strong>Example</strong>:  </p>
<p><strong>Relational Database</strong>:  </p>
<ul>
<li><code>expense</code> table with columns for <code>id</code>, <code>amount</code>, <code>category_id</code>, <code>date</code>.  </li>
</ul>
<p><strong>Document-Oriented Database</strong>:<br>
Collection: <code>expenses</code>  </p>
<ul>
<li>Document: <code>{ "id": 1, "amount": 100, "category": "Food", "date": "2024-01-01" }</code>  </li>
</ul>
<p><strong>Deliverable Section</strong>:  </p>
<ul>
<li>Component/Class descriptions.  </li>
<li>ER diagram, database schema, or collection structure.  </li>
</ul>
<p><strong>Resources</strong>:  </p>
<ul>
<li><a href="/rltoken/Th_zlYd_jwKjQ6Syql8lBQ" target="_blank" rel="noopener noreferrer">Guide to UML Class Diagrams</a>  </li>
<li><a href="/rltoken/Feuf-H8IVy6czGEHIdv_Lw" target="_blank" rel="noopener noreferrer">How to Design a Database For MVP?</a>  </li>
<li><a href="/rltoken/6MpAxtOVM5kfNf2emy7CDA" target="_blank" rel="noopener noreferrer">Entity Relationship Diagram (ERD) Tutorial - Part 1</a></li>
<li><a href="/rltoken/4HVW9ogLuHR2AKq5fClCvQ" target="_blank" rel="noopener noreferrer">Entity Relationship Diagram (ERD) Tutorial - Part 2</a></li>
</ul></div></div>

    <!-- Technical information (Repo) - inside task description -->
  </div>

  


  <!-- Score container - full width at the end (only when task has online checks) -->

  <!-- My Answer block - just above buttons -->

  <!-- Buttons block - separate block just under task description -->
      <div class="task-buttons-block">
        



  <div class="run-correction-button-wrapper ">
      <div class="task-no-checks-message alert alert-info text-center">
        <i class="fa fa-info-circle" aria-hidden="true"></i> This task has no automated checks. Complete the work described above and go to the next task when you are finished.
      </div>

    
  </div>

<div style="display: flex; align-items: flex-start; gap: 8px; flex-wrap: wrap;">



</div>

      </div>

  <div class="list-group">
    <!-- Task URLs -->

    <!-- Task Files -->



    <!-- Self-paced manual review -->

    <!-- Self validation checks -->

    <!-- Inline review your work section for students -->
  </div>

  <!-- Panel footer - Controls -->
  <div class="panel-footer task-result-footer" id="task-33280-result-footer" style="display: none;">
      
      
        <div class="modal fade users-done-modal" id="task-33280-users-done-modal" data-task-id="33280" data-batch-id="1470">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">×</span></button>
        <h4 class="modal-title">Students who are done with "2. Define Components, Classes, and Database Design"</h4>
      </div>
      <div class="modal-body">
        <div class="list-group">
        </div>
        <div class="spinner" style="display: none;">
          <div class="bounce1"></div>
          <div class="bounce2"></div>
          <div class="bounce3"></div>
        </div>
        <div class="error"></div>
      </div>
    </div>
  </div>
</div>



  </div>

</div>

      </div>
      <div class="task-container" data-role="task33281" data-position="4" id="task-num-3" style="display: none;">
        <div class="panel panel-default task-card " id="task-33281">
  <span id="user_id" data-id="14651"></span>

  <div class="panel-heading panel-heading-actions">
    <h3 class="panel-title" style="display: flex; align-items: center; justify-content: space-between; width: 100%;">
      <span>3. Create High-Level Sequence Diagrams</span>
      <div style="display: flex; align-items: center; gap: 10px;">
          <button class="btn btn-link task-help-icon" data-task-id="33281" data-batch-id="1470" data-toggle="modal" data-target="#task-33281-users-done-modal" data-placement="left" title="Help - Who has already finished the task" style="padding: 0; color: #666; text-decoration: none; font-size: inherit; vertical-align: baseline;">
            <i class="fa fa-users" style="font-size: inherit;"></i>
          </button>
      </div>
    </h3>
  </div>

  <div class="panel-body">
    <span id="user_id" data-id="14651"></span>

    <!-- Progress vs Score -->

    <!-- Task Body -->
    <div class="task-description-markdown" data-markdown="true" data-markdown-converted="true"><script type="application/json" class="task-markdown-data">"**Purpose**: To show how components or services interact for key use cases.  \r\n\r\n**Instructions**: \r\n\r\n- Identify 2-3 critical use cases (e.g., user logs in, retrieves data, saves a new record).  \r\n- Draw sequence diagrams showing interactions between components (e.g., front-end, back-end, database).  \r\n\r\n**Deliverable Section**:  \r\n\r\n- Sequence diagrams for key interactions.  \r\n\r\n**Resources**:  \r\n\r\n- [Guide to Sequence Diagrams](/rltoken/y6q9RfOnEtCrYRTUIabh4Q)  "</script><div class="task-description-content" data-markdown-converted="true"><p><strong>Purpose</strong>: To show how components or services interact for key use cases.  </p>
<p><strong>Instructions</strong>: </p>
<ul>
<li>Identify 2-3 critical use cases (e.g., user logs in, retrieves data, saves a new record).  </li>
<li>Draw sequence diagrams showing interactions between components (e.g., front-end, back-end, database).  </li>
</ul>
<p><strong>Deliverable Section</strong>:  </p>
<ul>
<li>Sequence diagrams for key interactions.  </li>
</ul>
<p><strong>Resources</strong>:  </p>
<ul>
<li><a href="/rltoken/y6q9RfOnEtCrYRTUIabh4Q" target="_blank" rel="noopener noreferrer">Guide to Sequence Diagrams</a></li>
</ul></div></div>

    <!-- Technical information (Repo) - inside task description -->
  </div>

  


  <!-- Score container - full width at the end (only when task has online checks) -->

  <!-- My Answer block - just above buttons -->

  <!-- Buttons block - separate block just under task description -->
      <div class="task-buttons-block">
        



  <div class="run-correction-button-wrapper ">
      <div class="task-no-checks-message alert alert-info text-center">
        <i class="fa fa-info-circle" aria-hidden="true"></i> This task has no automated checks. Complete the work described above and go to the next task when you are finished.
      </div>

    
  </div>

<div style="display: flex; align-items: flex-start; gap: 8px; flex-wrap: wrap;">



</div>

      </div>

  <div class="list-group">
    <!-- Task URLs -->

    <!-- Task Files -->



    <!-- Self-paced manual review -->

    <!-- Self validation checks -->

    <!-- Inline review your work section for students -->
  </div>

  <!-- Panel footer - Controls -->
  <div class="panel-footer task-result-footer" id="task-33281-result-footer" style="display: none;">
      
      
        <div class="modal fade users-done-modal" id="task-33281-users-done-modal" data-task-id="33281" data-batch-id="1470">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">×</span></button>
        <h4 class="modal-title">Students who are done with "3. Create High-Level Sequence Diagrams"</h4>
      </div>
      <div class="modal-body">
        <div class="list-group">
        </div>
        <div class="spinner" style="display: none;">
          <div class="bounce1"></div>
          <div class="bounce2"></div>
          <div class="bounce3"></div>
        </div>
        <div class="error"></div>
      </div>
    </div>
  </div>
</div>



  </div>

</div>

      </div>
      <div class="task-container" data-role="task33282" data-position="5" id="task-num-4" style="display: none;">
        <div class="panel panel-default task-card " id="task-33282">
  <span id="user_id" data-id="14651"></span>

  <div class="panel-heading panel-heading-actions">
    <h3 class="panel-title" style="display: flex; align-items: center; justify-content: space-between; width: 100%;">
      <span>4. Document External and Internal APIs</span>
      <div style="display: flex; align-items: center; gap: 10px;">
          <button class="btn btn-link task-help-icon" data-task-id="33282" data-batch-id="1470" data-toggle="modal" data-target="#task-33282-users-done-modal" data-placement="left" title="Help - Who has already finished the task" style="padding: 0; color: #666; text-decoration: none; font-size: inherit; vertical-align: baseline;">
            <i class="fa fa-users" style="font-size: inherit;"></i>
          </button>
      </div>
    </h3>
  </div>

  <div class="panel-body">
    <span id="user_id" data-id="14651"></span>

    <!-- Progress vs Score -->

    <!-- Task Body -->
    <div class="task-description-markdown" data-markdown="true" data-markdown-converted="true"><script type="application/json" class="task-markdown-data">"**Purpose**: To specify how the system interacts with external APIs and define its own API.  \r\n\r\n**Instructions**: \r\n\r\n- List **external APIs** the project will use, explaining why they were chosen.  \r\n- For the project’s API, define:  \r\n\t- URL path.  \r\n\t- HTTP method (GET, POST, etc.).  \r\n\t- Input format (JSON or query parameters).  \r\n\t- Output format (e.g., JSON structure).  \r\n\r\n**Deliverable Section**:  \r\n\r\n- List of external APIs.  \r\n- Table or detailed descriptions of internal API endpoints.  \r\n\r\n**Resources**:  \r\n\r\n- [Guide to RESTful APIs](/rltoken/dlxhYV2G0GADT0RiTwD6IQ) \r\n- [REST API Best Practices – REST Endpoint Design Examples](/rltoken/nOTVTssrZbfLY0jsqrKvAg)\r\n- [Good APIs Vs Bad APIs: 7 Tips for API Design](/rltoken/Zlc8ADE-srOWqIU1emLl0A)\r\n- [API Design 101: From Basics to Best Practices](/rltoken/NISBdwEMc7h-tjnIlygSgA)\r\n- [API Documentation Best Practices – Full Course](/rltoken/As2Nlu6xDfUxityUtWDIKQ)"</script><div class="task-description-content" data-markdown-converted="true"><p><strong>Purpose</strong>: To specify how the system interacts with external APIs and define its own API.  </p>
<p><strong>Instructions</strong>: </p>
<ul>
<li>List <strong>external APIs</strong> the project will use, explaining why they were chosen.  </li>
<li>For the project’s API, define:<br><ul>
<li>URL path.  </li>
<li>HTTP method (GET, POST, etc.).  </li>
<li>Input format (JSON or query parameters).  </li>
<li>Output format (e.g., JSON structure).  </li></ul></li>
</ul>
<p><strong>Deliverable Section</strong>:  </p>
<ul>
<li>List of external APIs.  </li>
<li>Table or detailed descriptions of internal API endpoints.  </li>
</ul>
<p><strong>Resources</strong>:  </p>
<ul>
<li><a href="/rltoken/dlxhYV2G0GADT0RiTwD6IQ" target="_blank" rel="noopener noreferrer">Guide to RESTful APIs</a> </li>
<li><a href="/rltoken/nOTVTssrZbfLY0jsqrKvAg" target="_blank" rel="noopener noreferrer">REST API Best Practices – REST Endpoint Design Examples</a></li>
<li><a href="/rltoken/Zlc8ADE-srOWqIU1emLl0A" target="_blank" rel="noopener noreferrer">Good APIs Vs Bad APIs: 7 Tips for API Design</a></li>
<li><a href="/rltoken/NISBdwEMc7h-tjnIlygSgA" target="_blank" rel="noopener noreferrer">API Design 101: From Basics to Best Practices</a></li>
<li><a href="/rltoken/As2Nlu6xDfUxityUtWDIKQ" target="_blank" rel="noopener noreferrer">API Documentation Best Practices – Full Course</a></li>
</ul></div></div>

    <!-- Technical information (Repo) - inside task description -->
  </div>

  


  <!-- Score container - full width at the end (only when task has online checks) -->

  <!-- My Answer block - just above buttons -->

  <!-- Buttons block - separate block just under task description -->
      <div class="task-buttons-block">
        



  <div class="run-correction-button-wrapper ">
      <div class="task-no-checks-message alert alert-info text-center">
        <i class="fa fa-info-circle" aria-hidden="true"></i> This task has no automated checks. Complete the work described above and go to the next task when you are finished.
      </div>

    
  </div>

<div style="display: flex; align-items: flex-start; gap: 8px; flex-wrap: wrap;">



</div>

      </div>

  <div class="list-group">
    <!-- Task URLs -->

    <!-- Task Files -->



    <!-- Self-paced manual review -->

    <!-- Self validation checks -->

    <!-- Inline review your work section for students -->
  </div>

  <!-- Panel footer - Controls -->
  <div class="panel-footer task-result-footer" id="task-33282-result-footer" style="display: none;">
      
      
        <div class="modal fade users-done-modal" id="task-33282-users-done-modal" data-task-id="33282" data-batch-id="1470">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">×</span></button>
        <h4 class="modal-title">Students who are done with "4. Document External and Internal APIs"</h4>
      </div>
      <div class="modal-body">
        <div class="list-group">
        </div>
        <div class="spinner" style="display: none;">
          <div class="bounce1"></div>
          <div class="bounce2"></div>
          <div class="bounce3"></div>
        </div>
        <div class="error"></div>
      </div>
    </div>
  </div>
</div>



  </div>

</div>

      </div>
      <div class="task-container" data-role="task33283" data-position="6" id="task-num-5" style="display: none;">
        <div class="panel panel-default task-card " id="task-33283">
  <span id="user_id" data-id="14651"></span>

  <div class="panel-heading panel-heading-actions">
    <h3 class="panel-title" style="display: flex; align-items: center; justify-content: space-between; width: 100%;">
      <span>5. Plan SCM and QA Strategies</span>
      <div style="display: flex; align-items: center; gap: 10px;">
          <button class="btn btn-link task-help-icon" data-task-id="33283" data-batch-id="1470" data-toggle="modal" data-target="#task-33283-users-done-modal" data-placement="left" title="Help - Who has already finished the task" style="padding: 0; color: #666; text-decoration: none; font-size: inherit; vertical-align: baseline;">
            <i class="fa fa-users" style="font-size: inherit;"></i>
          </button>
      </div>
    </h3>
  </div>

  <div class="panel-body">
    <span id="user_id" data-id="14651"></span>

    <!-- Progress vs Score -->

    <!-- Task Body -->
    <div class="task-description-markdown" data-markdown="true" data-markdown-converted="true"><script type="application/json" class="task-markdown-data">"**Purpose**: To establish procedures for managing code, the development lifecycle, and ensuring quality.  \r\n\r\n**Instructions**: \r\n\r\n- Define **SCM Processes**:  \r\n\t- Use Git or a similar tool for version control.  \r\n\t- Establish branching strategies (e.g., main, development, feature branches).  \r\n\t- Plan for regular commits, code reviews, and pull requests.  \r\n- Plan **QA Processes**:  \r\n\t- Define a testing strategy (e.g., unit tests, integration tests).  \r\n\t- Specify tools for testing (e.g., Jest, Postman).  \r\n\t- Plan a deployment pipeline for staging and production environments.  \r\n\r\n**Example**:\r\n\r\n- **SCM**: Feature branches for each task, with code reviewed before merging into the development branch.  \r\n- **QA**: Automated unit tests for API endpoints and manual testing for critical user flows.  \r\n\r\n**Deliverable Section**:\r\n\r\n- SCM strategy (branching, code reviews).  \r\n- QA strategy (testing tools, types of tests).  \r\n\r\n**Resources**:\r\n\r\n- [Git Branching Strategies](/rltoken/NDNG-7qAL8K54xBSiFVpJA)  \r\n- [What is End-to-End Testing? - A Complete Guide](/rltoken/3KEBuUNy_h8-orjz7Pxwlw)  "</script><div class="task-description-content" data-markdown-converted="true"><p><strong>Purpose</strong>: To establish procedures for managing code, the development lifecycle, and ensuring quality.  </p>
<p><strong>Instructions</strong>: </p>
<ul>
<li>Define <strong>SCM Processes</strong>:<br><ul>
<li>Use Git or a similar tool for version control.  </li>
<li>Establish branching strategies (e.g., main, development, feature branches).  </li>
<li>Plan for regular commits, code reviews, and pull requests.  </li></ul></li>
<li>Plan <strong>QA Processes</strong>:<br><ul>
<li>Define a testing strategy (e.g., unit tests, integration tests).  </li>
<li>Specify tools for testing (e.g., Jest, Postman).  </li>
<li>Plan a deployment pipeline for staging and production environments.  </li></ul></li>
</ul>
<p><strong>Example</strong>:</p>
<ul>
<li><strong>SCM</strong>: Feature branches for each task, with code reviewed before merging into the development branch.  </li>
<li><strong>QA</strong>: Automated unit tests for API endpoints and manual testing for critical user flows.  </li>
</ul>
<p><strong>Deliverable Section</strong>:</p>
<ul>
<li>SCM strategy (branching, code reviews).  </li>
<li>QA strategy (testing tools, types of tests).  </li>
</ul>
<p><strong>Resources</strong>:</p>
<ul>
<li><a href="/rltoken/NDNG-7qAL8K54xBSiFVpJA" target="_blank" rel="noopener noreferrer">Git Branching Strategies</a>  </li>
<li><a href="/rltoken/3KEBuUNy_h8-orjz7Pxwlw" target="_blank" rel="noopener noreferrer">What is End-to-End Testing? - A Complete Guide</a></li>
</ul></div></div>

    <!-- Technical information (Repo) - inside task description -->
  </div>

  


  <!-- Score container - full width at the end (only when task has online checks) -->

  <!-- My Answer block - just above buttons -->

  <!-- Buttons block - separate block just under task description -->
      <div class="task-buttons-block">
        



  <div class="run-correction-button-wrapper ">
      <div class="task-no-checks-message alert alert-info text-center">
        <i class="fa fa-info-circle" aria-hidden="true"></i> This task has no automated checks. Complete the work described above and go to the next task when you are finished.
      </div>

    
  </div>

<div style="display: flex; align-items: flex-start; gap: 8px; flex-wrap: wrap;">



</div>

      </div>

  <div class="list-group">
    <!-- Task URLs -->

    <!-- Task Files -->



    <!-- Self-paced manual review -->

    <!-- Self validation checks -->

    <!-- Inline review your work section for students -->
  </div>

  <!-- Panel footer - Controls -->
  <div class="panel-footer task-result-footer" id="task-33283-result-footer" style="display: none;">
      
      
        <div class="modal fade users-done-modal" id="task-33283-users-done-modal" data-task-id="33283" data-batch-id="1470">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">×</span></button>
        <h4 class="modal-title">Students who are done with "5. Plan SCM and QA Strategies"</h4>
      </div>
      <div class="modal-body">
        <div class="list-group">
        </div>
        <div class="spinner" style="display: none;">
          <div class="bounce1"></div>
          <div class="bounce2"></div>
          <div class="bounce3"></div>
        </div>
        <div class="error"></div>
      </div>
    </div>
  </div>
</div>



  </div>

</div>

      </div>
      <div class="task-container" data-role="task33284" data-position="7" id="task-num-6" style="display: none;">
        <div class="panel panel-default task-card " id="task-33284">
  <span id="user_id" data-id="14651"></span>

  <div class="panel-heading panel-heading-actions">
    <h3 class="panel-title" style="display: flex; align-items: center; justify-content: space-between; width: 100%;">
      <span>6. Deliverable: Technical Documentation</span>
      <div style="display: flex; align-items: center; gap: 10px;">
          <button class="btn btn-link task-help-icon" data-task-id="33284" data-batch-id="1470" data-toggle="modal" data-target="#task-33284-users-done-modal" data-placement="left" title="Help - Who has already finished the task" style="padding: 0; color: #666; text-decoration: none; font-size: inherit; vertical-align: baseline;">
            <i class="fa fa-users" style="font-size: inherit;"></i>
          </button>
      </div>
    </h3>
  </div>

  <div class="panel-body">
    <span id="user_id" data-id="14651"></span>

    <!-- Progress vs Score -->

    <!-- Task Body -->
    <div class="task-description-markdown" data-markdown="true" data-markdown-converted="true"><script type="application/json" class="task-markdown-data">"The final document should include (when applicable):\r\n\r\n- User Stories and Mockups: Prioritized stories and mockups if applicable.\r\n- System Architecture: High-level diagram.\r\n- Components, Classes, and Database Design: ER diagram, database schema, or collection structure.\r\n- Sequence Diagrams: Illustrating key interactions.\r\n- API Specifications: External APIs and internal API endpoints.\r\n- SCM and QA Plans: Strategies for source control and testing.\r\n- Technical Justifications: Rationales for chosen technologies and designs."</script><div class="task-description-content" data-markdown-converted="true"><p>The final document should include (when applicable):</p>
<ul>
<li>User Stories and Mockups: Prioritized stories and mockups if applicable.</li>
<li>System Architecture: High-level diagram.</li>
<li>Components, Classes, and Database Design: ER diagram, database schema, or collection structure.</li>
<li>Sequence Diagrams: Illustrating key interactions.</li>
<li>API Specifications: External APIs and internal API endpoints.</li>
<li>SCM and QA Plans: Strategies for source control and testing.</li>
<li>Technical Justifications: Rationales for chosen technologies and designs.</li>
</ul></div></div>

    <!-- Technical information (Repo) - inside task description -->
  </div>

  


  <!-- Score container - full width at the end (only when task has online checks) -->
    
    <div class="task-score-block">
      <h4 class="task-section-heading">Score of the task</h4>
      <div id="task-33284-score-info-container" class="task-result-toggle task-score-in-description" data-task-id="33284" style="background: linear-gradient(135deg, #f8d7da 0%, #f5c6cb 100%); border-radius: 8px; padding: 12px 16px; border: 2px solid #dc3545; box-shadow: 0 2px 4px rgba(0,0,0,0.1); cursor: pointer;">
        <div class="text-center">
          <div style="font-size: 32px; font-weight: 900; line-height: 1; margin-bottom: 4px;" class="text-danger">
            <span class="text-danger" id="task-33284-score-info-score" style="text-shadow: 0 1px 2px rgba(0,0,0,0.1);">0</span>
            <span class="text-muted" id="task-33284-score-info-points" style="font-size: 20px; font-weight: 600;">/40</span>
            <span class="text-muted" style="font-size: 14px; font-weight: 500; margin-left: 4px;">
              pts
            </span>
          </div>
          <div style="margin-top: 6px;">
            <span class="label label-danger" id="task-33284-score-info-percentage" style="font-size: 13px; padding: 4px 10px; font-weight: bold; border-radius: 12px;">0.0%</span>
          </div>
          <div id="task-33284-correction-requests-container" style="margin-top: 8px; display: none;">
            <span class="label label-success task-result-toggle" id="task-33284-correction-requests-label" data-task-id="33284" style="font-size: 11px; padding: 4px 8px; cursor: pointer; display: inline-block;">
              <span class="glyphicon glyphicon-exclamation-sign"></span> <span id="task-33284-correction-requests-count">0</span> correction requests
            </span>
          </div>
        </div>
      </div>
    </div>

  <!-- My Answer block - just above buttons -->

  <!-- Buttons block - separate block just under task description -->
      <div class="task-buttons-block">
        




<div style="display: flex; align-items: flex-start; gap: 8px; flex-wrap: wrap;">

</div>

      </div>

  <div class="list-group">
    <!-- Task URLs -->
      <div class="list-group-item">
        <div class="blog_post_div">
          <h4>Add URLs here:</h4>

          <div class="input-group">
            <input id="input_33284" type="text" value="" class="form-control">
            <span class="input-group-btn">
              <button data-task-requesting="0" data-user-id="14651" data-task-id="33284" type="button" class="add_task_url btn btn-primary">
                Save
              </button>
            </span>
          </div>

          <div class="task_url_error_msg" data-task-id="33284"></div>

          <ol class="list_33284 sm-gap">
          </ol>

        </div>
      </div>

    <!-- Task Files -->



    <!-- Self-paced manual review -->

    <!-- Self validation checks -->

    <!-- Inline review your work section for students -->
  </div>

  <!-- Panel footer - Controls -->
  <div class="panel-footer task-result-footer" id="task-33284-result-footer" style="display: none;">
      
      
        <div class="modal fade users-done-modal" id="task-33284-users-done-modal" data-task-id="33284" data-batch-id="1470">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">×</span></button>
        <h4 class="modal-title">Students who are done with "6. Deliverable: Technical Documentation"</h4>
      </div>
      <div class="modal-body">
        <div class="list-group">
        </div>
        <div class="spinner" style="display: none;">
          <div class="bounce1"></div>
          <div class="bounce2"></div>
          <div class="bounce3"></div>
        </div>
        <div class="error"></div>
      </div>
    </div>
  </div>
</div>



  </div>

</div>

      </div>

    <!-- Task List Header with Progress Indicator -->
    <div class="panel panel-default" style="margin-top: 20px; margin-bottom: 20px; background-color: #f5f5f5; border-radius: 8px;">
      <div class="panel-body" style="padding: 20px;">
        <div class="d-flex align-items-center justify-content-center mb-3">
          <div style="margin-right: 10px;">
            <svg class="tasks-list-header-svg" width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <!-- Hamburger menu lines -->
              <path d="M3 6h18M3 12h18M3 18h18" stroke="#dc3545" stroke-width="2" stroke-linecap="round"></path>
              <!-- Checkmarks on top two lines -->
              <path d="M6 6L8 8L10 6" stroke="#dc3545" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" fill="none"></path>
              <path d="M6 12L8 14L10 12" stroke="#dc3545" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" fill="none"></path>
              <!-- Dot on bottom line -->
              <circle cx="8" cy="18" r="2" fill="#dc3545"></circle>
            </svg>
          </div>
          <h3 class="panel-title" style="margin: 0; font-weight: bold; color: #333;">
            Tasks list
          </h3>
        </div>
        
        <!-- Progress Indicator -->
        <div id="task-progress-indicator-wrapper" style="margin: 20px 0; overflow-x: auto; overflow-y: hidden; -webkit-overflow-scrolling: touch; scrollbar-width: none; -ms-overflow-style: none; width: 100%;">
          <style>
            #task-progress-indicator-wrapper::-webkit-scrollbar {
              display: none;
            }
            #task-progress-indicator {
              width: 100%;
            }
          </style>
          <div id="task-progress-indicator" class="d-flex align-items-center justify-content-center" style="min-width: max-content; padding: 10px 0; width: 100%;">
              
              <!-- Task Circle -->
              <div class="task-progress-item d-flex align-items-center" data-task-index="0">
                <div class="task-progress-circle task-progress-circle--current" data-task-index="0" style="
                       width: 40px;
                       height: 40px;
                       border-radius: 50%;
                       border: 2px solid #dc3545;
                       background-color: #fff;
                       display: flex;
                       align-items: center;
                       justify-content: center;
                       font-weight: bold;
                       color: #dc3545;
                       font-size: 16px;
                       cursor: pointer;
                       flex-shrink: 0;
                     ">
                  0
                </div>
                
                <!-- Connector Line -->
                  <div class="task-connector-line" style="
                         width: 40px;
                         height: 2px;
                         background-color: #d3d3d3;
                         margin: 0 5px;
                         flex-shrink: 0;
                       "></div>
              </div>
              
              <!-- Task Circle -->
              <div class="task-progress-item d-flex align-items-center" data-task-index="1">
                <div class="task-progress-circle" data-task-index="1" style="
                       width: 40px;
                       height: 40px;
                       border-radius: 50%;
                       border: 2px solid #d3d3d3;
                       background-color: #fff;
                       display: flex;
                       align-items: center;
                       justify-content: center;
                       font-weight: bold;
                       color: #666;
                       font-size: 16px;
                       cursor: pointer;
                       flex-shrink: 0;
                     ">
                  1
                </div>
                
                <!-- Connector Line -->
                  <div class="task-connector-line" style="
                         width: 40px;
                         height: 2px;
                         background-color: #d3d3d3;
                         margin: 0 5px;
                         flex-shrink: 0;
                       "></div>
              </div>
              
              <!-- Task Circle -->
              <div class="task-progress-item d-flex align-items-center" data-task-index="2">
                <div class="task-progress-circle" data-task-index="2" style="
                       width: 40px;
                       height: 40px;
                       border-radius: 50%;
                       border: 2px solid #d3d3d3;
                       background-color: #fff;
                       display: flex;
                       align-items: center;
                       justify-content: center;
                       font-weight: bold;
                       color: #666;
                       font-size: 16px;
                       cursor: pointer;
                       flex-shrink: 0;
                     ">
                  2
                </div>
                
                <!-- Connector Line -->
                  <div class="task-connector-line" style="
                         width: 40px;
                         height: 2px;
                         background-color: #d3d3d3;
                         margin: 0 5px;
                         flex-shrink: 0;
                       "></div>
              </div>
              
              <!-- Task Circle -->
              <div class="task-progress-item d-flex align-items-center" data-task-index="3">
                <div class="task-progress-circle" data-task-index="3" style="
                       width: 40px;
                       height: 40px;
                       border-radius: 50%;
                       border: 2px solid #d3d3d3;
                       background-color: #fff;
                       display: flex;
                       align-items: center;
                       justify-content: center;
                       font-weight: bold;
                       color: #666;
                       font-size: 16px;
                       cursor: pointer;
                       flex-shrink: 0;
                     ">
                  3
                </div>
                
                <!-- Connector Line -->
                  <div class="task-connector-line" style="
                         width: 40px;
                         height: 2px;
                         background-color: #d3d3d3;
                         margin: 0 5px;
                         flex-shrink: 0;
                       "></div>
              </div>
              
              <!-- Task Circle -->
              <div class="task-progress-item d-flex align-items-center" data-task-index="4">
                <div class="task-progress-circle" data-task-index="4" style="
                       width: 40px;
                       height: 40px;
                       border-radius: 50%;
                       border: 2px solid #d3d3d3;
                       background-color: #fff;
                       display: flex;
                       align-items: center;
                       justify-content: center;
                       font-weight: bold;
                       color: #666;
                       font-size: 16px;
                       cursor: pointer;
                       flex-shrink: 0;
                     ">
                  4
                </div>
                
                <!-- Connector Line -->
                  <div class="task-connector-line" style="
                         width: 40px;
                         height: 2px;
                         background-color: #d3d3d3;
                         margin: 0 5px;
                         flex-shrink: 0;
                       "></div>
              </div>
              
              <!-- Task Circle -->
              <div class="task-progress-item d-flex align-items-center" data-task-index="5">
                <div class="task-progress-circle" data-task-index="5" style="
                       width: 40px;
                       height: 40px;
                       border-radius: 50%;
                       border: 2px solid #d3d3d3;
                       background-color: #fff;
                       display: flex;
                       align-items: center;
                       justify-content: center;
                       font-weight: bold;
                       color: #666;
                       font-size: 16px;
                       cursor: pointer;
                       flex-shrink: 0;
                     ">
                  5
                </div>
                
                <!-- Connector Line -->
                  <div class="task-connector-line" style="
                         width: 40px;
                         height: 2px;
                         background-color: #d3d3d3;
                         margin: 0 5px;
                         flex-shrink: 0;
                       "></div>
              </div>
              
              <!-- Task Circle -->
              <div class="task-progress-item d-flex align-items-center" data-task-index="6">
                <div class="task-progress-circle" data-task-index="6" style="
                       width: 40px;
                       height: 40px;
                       border-radius: 50%;
                       border: 2px solid #d3d3d3;
                       background-color: #fff;
                       display: flex;
                       align-items: center;
                       justify-content: center;
                       font-weight: bold;
                       color: #666;
                       font-size: 16px;
                       cursor: pointer;
                       flex-shrink: 0;
                     ">
                  6
                </div>
                
                <!-- Connector Line -->
              </div>
          </div>
        </div>
        
        <!-- Navigation Buttons -->
        <div id="task-list-nav-buttons" class="d-flex justify-content-between align-items-center" style="margin-top: 20px;">
            <div></div>
          
          <span id="task-counter" style="color: #666; font-weight: bold;" data-translation-template="Task %{current} of %{total}">Task 0 of 6</span>
          
            <button id="task-nav-next" class="btn btn-primary" data-task-index="1">
              <span class="glyphicon glyphicon-chevron-right" aria-hidden="true"></span>
            </button>
        </div>
      </div>
    </div>

  </div>
  
    <div class="col-sm-12 col-md-12 hidden-lg">
        <div data-react-class="projects/ProjectReview" data-react-props="{&quot;style&quot;:&quot;line&quot;,&quot;correction&quot;:{&quot;statusURI&quot;:&quot;/corrections/1958071/status_self_paced.json&quot;,&quot;startReviewURI&quot;:&quot;/corrections/1958071/start_auto_review_self_paced.json&quot;},&quot;csrfToken&quot;:&quot;epcPzQSsBeFnqYQwslqvzWNcAE5R818AhengkaLAvNNxEErDEuU3lAk5N-xBxIS_qd8O1DQ8RaKpIQdTqF6L6Q&quot;,&quot;nextProject&quot;:{&quot;details&quot;:{&quot;curriculum_completed&quot;:false,&quot;message&quot;:&quot;Next project: Portfolio Project - MVP Development \u0026 Execution  \u0026 Technical Manual Review (Stage 4 - France)&quot;,&quot;uri&quot;:&quot;/projects/3665&quot;},&quot;fetchURI&quot;:&quot;/projects/3391/next&quot;},&quot;pollingInterval&quot;:10000,&quot;progress&quot;:{&quot;auto_review&quot;:{&quot;can_execute&quot;:true,&quot;completion&quot;:null,&quot;inability_to_execute_reason&quot;:null},&quot;tasks&quot;:[{&quot;id&quot;:33278,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:0,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0},{&quot;id&quot;:33279,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:0,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0},{&quot;id&quot;:33280,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:0,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0},{&quot;id&quot;:33281,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:0,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0},{&quot;id&quot;:33282,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:0,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0},{&quot;id&quot;:33283,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:0,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0},{&quot;id&quot;:33284,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:40,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0}],&quot;summary&quot;:{&quot;completion&quot;:0.0,&quot;score&quot;:{&quot;mandatory&quot;:null,&quot;optional&quot;:null}},&quot;can_skip&quot;:true,&quot;can_start_peer_review&quot;:false},&quot;peerReview&quot;:{&quot;availableReviewersURI&quot;:&quot;/corrections/1958071/available_reviewers.json&quot;,&quot;canReviewPeerDirectly&quot;:false,&quot;correctCorrectionURI&quot;:&quot;https://intranet.hbtn.io/corrections/1958071/correct&quot;,&quot;qaReviewsURI&quot;:&quot;/corrections/to_review&quot;,&quot;readyForReviewURI&quot;:&quot;/corrections/1958071/toggle_ready_for_review.json&quot;,&quot;reviewDeadline&quot;:null,&quot;synchronousManualReview&quot;:false},&quot;project&quot;:{&quot;completion&quot;:0.0,&quot;id&quot;:3391,&quot;index&quot;:0,&quot;isAccessible&quot;:true,&quot;isOptional&quot;:false,&quot;imagePath&quot;:&quot;/assets/pathway/001_color-bb105595db22648e67fe1bf13ccc170165764f9c481034cdfd49dbb416af34af.png&quot;,&quot;name&quot;:&quot;Portfolio Project - Technical Documentation (Stage 3)&quot;,&quot;score&quot;:{&quot;mandatory&quot;:null,&quot;optional&quot;:null},&quot;tasksCount&quot;:0,&quot;correctionType&quot;:&quot;only_manual&quot;},&quot;skipURI&quot;:&quot;/corrections/1958071/skip&quot;,&quot;taskLevelReviewTypeHumanized&quot;:null,&quot;hasManualChecks&quot;:true}" data-react-cache-id="projects/ProjectReview-0"><div class="panel panel-default"><div class="panel-heading"><h3 class="panel-title">Score</h3></div><div class="panel-body"><div class="align-items-center gap-5 d-flex"><div class="pathway" style="padding: 10px 30px 40px;"><div class="project-circle project-circle-on-tile" style="border-radius: 100%; box-shadow: rgb(229, 230, 230) 10px 20px 10px; height: 125px; margin: auto; padding: 5px; width: 125px;"><div data-test-id="CircularProgressbarWithChildren"><div style="position: relative; width: 100%; height: 100%;"><svg class="CircularProgressbar " viewBox="0 0 100 100" data-test-id="CircularProgressbar" style="height: 115px; vertical-align: middle; width: 115px;"><path class="CircularProgressbar-trail" d="
      M 50,50
      m 0,-48.5
      a 48.5,48.5 0 1 1 0,97
      a 48.5,48.5 0 1 1 0,-97
    " stroke-width="3" fill-opacity="0" style="stroke-dasharray: 304.734px, 304.734px; stroke-dashoffset: 0px;"></path><path class="CircularProgressbar-path" d="
      M 50,50
      m 0,-48.5
      a 48.5,48.5 0 1 1 0,97
      a 48.5,48.5 0 1 1 0,-97
    " stroke-width="3" fill-opacity="0" style="stroke-dasharray: 304.734px, 304.734px; stroke-dashoffset: 304.734px;"></path></svg><div data-test-id="CircularProgressbarWithChildren__children" style="position: absolute; width: 100%; height: 100%; margin-top: -100%; display: flex; flex-direction: column; justify-content: center; align-items: center;"><div class="position-relative"><div class="align-items-center d-flex justify-content-center project-circle-body active" style="border-radius: 100%; height: 100px; width: 100px;"><img alt="Project badge" src="/assets/pathway/001_color-bb105595db22648e67fe1bf13ccc170165764f9c481034cdfd49dbb416af34af.png" width="60%"></div><div class="p-1 position-absolute project-circle-score text-center" style="border-radius: 10px; width: auto; max-width: 100%; min-width: 120px; left: 50%; transform: translateX(-50%);"><span data-container="body" data-html="false" data-placement="auto top" data-toggle="tooltip" title="" data-original-title="Score Mandatory Tasks"><span class="d-block">0%</span></span></div></div></div></div></div></div></div><div style="display: flex; flex-direction: column; justify-content: center; align-items: center;"><p class="mb-2 text-primary"></p><p>When you are ready to be reviewed, share your link to your peers.</p><div class="modal fade" id="available-reviewers-modal"><div class="modal-dialog"><div class="modal-content"><div class="modal-header"><button aria-label="Close" class="close" data-dismiss="modal" type="button"><span aria-hidden="true">×</span></button><h4 class="modal-title">Contact one of your peers</h4></div><div class="modal-body"><div class="block-spinner" style="text-align: center;"><div style="animation: 1.4s ease-in-out -0.32s infinite normal both running sk-bouncedelay; background-color: rgb(51, 51, 51); border-radius: 50%; display: inline-block; height: 18px; width: 18px;"></div><div style="animation: 1.4s ease-in-out -0.16s infinite normal both running sk-bouncedelay; background-color: rgb(51, 51, 51); border-radius: 50%; display: inline-block; height: 18px; width: 18px;"></div><div style="animation: 1.4s ease-in-out 0s infinite normal both running sk-bouncedelay; background-color: rgb(51, 51, 51); border-radius: 50%; display: inline-block; height: 18px; width: 18px;"></div></div></div></div></div></div><div class="input-group d-block my-2"><span class="form-control user-select-all max-width-250-ellipsis">https://intranet.hbtn.io/corrections/1958071/correct</span><span class="input-group-btn"><a class="btn btn-default"><span data-container="body" data-html="false" data-placement="auto top" data-toggle="tooltip" title="" data-original-title="Click to copy"><span role="button"><i aria-hidden="true" class="fa fa-clipboard fa-fw"></i></span></span></a></span></div></div></div></div></div></div>

      
          <div class="panel panel-default project-navigation-buttons" style="margin-bottom: 20px; margin-top: 20px; clear: both;">
            <div class="panel-body">
              <div class="d-flex justify-content-around flex-wrap" style="gap: 10px;">
                  <div>
                    <a data-toggle="tooltip" title="" class="btn btn-primary" role="button" href="/projects/3663" data-original-title="Portfolio Project - Project Planning (Stage 2 - France)">
                      <span class="glyphicon glyphicon-arrow-left" aria-hidden="true"></span> Previous project
</a>                  </div>
                  <div>
                      <form action="/corrections/1958071/skip" method="post" style="display: inline;">
                        <input name="authenticity_token" type="hidden" value="-OopP62KXJHOFZ8YAEz4apCxjyN-lYgPT5nvKchgfMnzbWwxu8Nu5KCFLMTz0tMYWjKBuRtakq1jUQjrwv5L8w">
                        <button class="btn btn-primary" type="submit">
                          Next project <span class="glyphicon glyphicon-arrow-right" aria-hidden="true"></span>
                        </button>
                      </form>
                  </div>
              </div>
            </div>
          </div>
    </div>

  <div class="col-xl-3 col-lg-4 hidden-xs hidden-sm hidden-md sticky-nav">
          <div data-react-class="projects/ProjectReview" data-react-props="{&quot;style&quot;:&quot;column&quot;,&quot;correction&quot;:{&quot;statusURI&quot;:&quot;/corrections/1958071/status_self_paced.json&quot;,&quot;startReviewURI&quot;:&quot;/corrections/1958071/start_auto_review_self_paced.json&quot;},&quot;csrfToken&quot;:&quot;-fCRq9MVs5eVgKlJRJeMqCHasIZrcEyaErsZzIvRcbTyd9SlxVyB4vsQGpW3Cafa61m-HA6_Vjg-c_4OgU9Gjg&quot;,&quot;nextProject&quot;:{&quot;details&quot;:{&quot;curriculum_completed&quot;:false,&quot;message&quot;:&quot;Next project: Portfolio Project - MVP Development \u0026 Execution  \u0026 Technical Manual Review (Stage 4 - France)&quot;,&quot;uri&quot;:&quot;/projects/3665&quot;},&quot;fetchURI&quot;:&quot;/projects/3391/next&quot;},&quot;pollingInterval&quot;:10000,&quot;progress&quot;:{&quot;auto_review&quot;:{&quot;can_execute&quot;:true,&quot;completion&quot;:null,&quot;inability_to_execute_reason&quot;:null},&quot;tasks&quot;:[{&quot;id&quot;:33278,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:0,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0},{&quot;id&quot;:33279,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:0,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0},{&quot;id&quot;:33280,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:0,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0},{&quot;id&quot;:33281,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:0,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0},{&quot;id&quot;:33282,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:0,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0},{&quot;id&quot;:33283,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:0,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0},{&quot;id&quot;:33284,&quot;progress_score&quot;:{&quot;progress&quot;:0.0,&quot;score&quot;:0.0},&quot;score_info&quot;:{&quot;passed&quot;:false,&quot;points&quot;:40,&quot;score&quot;:0},&quot;correction_requests_count&quot;:0}],&quot;summary&quot;:{&quot;completion&quot;:0.0,&quot;score&quot;:{&quot;mandatory&quot;:null,&quot;optional&quot;:null}},&quot;can_skip&quot;:true,&quot;can_start_peer_review&quot;:false},&quot;peerReview&quot;:{&quot;availableReviewersURI&quot;:&quot;/corrections/1958071/available_reviewers.json&quot;,&quot;canReviewPeerDirectly&quot;:false,&quot;correctCorrectionURI&quot;:&quot;https://intranet.hbtn.io/corrections/1958071/correct&quot;,&quot;qaReviewsURI&quot;:&quot;/corrections/to_review&quot;,&quot;readyForReviewURI&quot;:&quot;/corrections/1958071/toggle_ready_for_review.json&quot;,&quot;reviewDeadline&quot;:null,&quot;synchronousManualReview&quot;:false},&quot;project&quot;:{&quot;completion&quot;:0.0,&quot;id&quot;:3391,&quot;index&quot;:0,&quot;isAccessible&quot;:true,&quot;isOptional&quot;:false,&quot;imagePath&quot;:&quot;/assets/pathway/001_color-bb105595db22648e67fe1bf13ccc170165764f9c481034cdfd49dbb416af34af.png&quot;,&quot;name&quot;:&quot;Portfolio Project - Technical Documentation (Stage 3)&quot;,&quot;score&quot;:{&quot;mandatory&quot;:null,&quot;optional&quot;:null},&quot;tasksCount&quot;:0,&quot;correctionType&quot;:&quot;only_manual&quot;},&quot;skipURI&quot;:&quot;/corrections/1958071/skip&quot;,&quot;taskLevelReviewTypeHumanized&quot;:null,&quot;hasManualChecks&quot;:true}" data-react-cache-id="projects/ProjectReview-0"><div class="panel panel-default"><div class="panel-heading"><h3 class="panel-title">Score</h3></div><div class="panel-body"><div class="align-items-center gap-5 "><div class="pathway" style="padding: 10px 30px 40px;"><div class="project-circle project-circle-on-tile" style="border-radius: 100%; box-shadow: rgb(229, 230, 230) 10px 20px 10px; height: 125px; margin: auto; padding: 5px; width: 125px;"><div data-test-id="CircularProgressbarWithChildren"><div style="position: relative; width: 100%; height: 100%;"><svg class="CircularProgressbar " viewBox="0 0 100 100" data-test-id="CircularProgressbar" style="height: 115px; vertical-align: middle; width: 115px;"><path class="CircularProgressbar-trail" d="
      M 50,50
      m 0,-48.5
      a 48.5,48.5 0 1 1 0,97
      a 48.5,48.5 0 1 1 0,-97
    " stroke-width="3" fill-opacity="0" style="stroke-dasharray: 304.734px, 304.734px; stroke-dashoffset: 0px;"></path><path class="CircularProgressbar-path" d="
      M 50,50
      m 0,-48.5
      a 48.5,48.5 0 1 1 0,97
      a 48.5,48.5 0 1 1 0,-97
    " stroke-width="3" fill-opacity="0" style="stroke-dasharray: 304.734px, 304.734px; stroke-dashoffset: 304.734px;"></path></svg><div data-test-id="CircularProgressbarWithChildren__children" style="position: absolute; width: 100%; height: 100%; margin-top: -100%; display: flex; flex-direction: column; justify-content: center; align-items: center;"><div class="position-relative"><div class="align-items-center d-flex justify-content-center project-circle-body active" style="border-radius: 100%; height: 100px; width: 100px;"><img alt="Project badge" src="/assets/pathway/001_color-bb105595db22648e67fe1bf13ccc170165764f9c481034cdfd49dbb416af34af.png" width="60%"></div><div class="p-1 position-absolute project-circle-score text-center" style="border-radius: 10px; width: auto; max-width: 100%; min-width: 120px; left: 50%; transform: translateX(-50%);"><span data-container="body" data-html="false" data-placement="auto top" data-toggle="tooltip" title="" data-original-title="Score Mandatory Tasks"><span class="d-block">0%</span></span></div></div></div></div></div></div></div><div style="display: flex; flex-direction: column; justify-content: center; align-items: center;"><p class="mb-2 text-primary"></p><p>When you are ready to be reviewed, share your link to your peers.</p><div class="modal fade" id="available-reviewers-modal"><div class="modal-dialog"><div class="modal-content"><div class="modal-header"><button aria-label="Close" class="close" data-dismiss="modal" type="button"><span aria-hidden="true">×</span></button><h4 class="modal-title">Contact one of your peers</h4></div><div class="modal-body"><div class="block-spinner" style="text-align: center;"><div style="animation: 1.4s ease-in-out -0.32s infinite normal both running sk-bouncedelay; background-color: rgb(51, 51, 51); border-radius: 50%; display: inline-block; height: 18px; width: 18px;"></div><div style="animation: 1.4s ease-in-out -0.16s infinite normal both running sk-bouncedelay; background-color: rgb(51, 51, 51); border-radius: 50%; display: inline-block; height: 18px; width: 18px;"></div><div style="animation: 1.4s ease-in-out 0s infinite normal both running sk-bouncedelay; background-color: rgb(51, 51, 51); border-radius: 50%; display: inline-block; height: 18px; width: 18px;"></div></div></div></div></div></div><div class="input-group d-block my-2"><span class="form-control user-select-all max-width-250-ellipsis">https://intranet.hbtn.io/corrections/1958071/correct</span><span class="input-group-btn"><a class="btn btn-default"><span data-container="body" data-html="false" data-placement="auto top" data-toggle="tooltip" title="" data-original-title="Click to copy"><span role="button"><i aria-hidden="true" class="fa fa-clipboard fa-fw"></i></span></span></a></span></div></div></div></div></div></div>

        
            <div class="panel panel-default project-navigation-buttons" style="margin-bottom: 20px; margin-top: 20px; clear: both;">
              <div class="panel-body">
                <div class="d-flex justify-content-around flex-wrap" style="gap: 10px;">
                    <div>
                      <a data-toggle="tooltip" title="" class="btn btn-primary" role="button" href="/projects/3663" data-original-title="Portfolio Project - Project Planning (Stage 2 - France)">
                        <span class="glyphicon glyphicon-arrow-left" aria-hidden="true"></span> Previous project
</a>                    </div>
                    <div>
                        <form action="/corrections/1958071/skip" method="post" style="display: inline;">
                          <input name="authenticity_token" type="hidden" value="-OopP62KXJHOFZ8YAEz4apCxjyN-lYgPT5nvKchgfMnzbWwxu8Nu5KCFLMTz0tMYWjKBuRtakq1jUQjrwv5L8w">
                          <button class="btn btn-primary" type="submit">
                            Next project <span class="glyphicon glyphicon-arrow-right" aria-hidden="true"></span>
                          </button>
                        </form>
                    </div>
                </div>
              </div>
            </div>

    <div class="panel panel-default task-card">
      <div class="panel-heading panel-heading-actions">
        <h3 class="panel-title">
          Tasks list
        </h3>
      </div>
      <div class="panel-body task-list">
          <div class="task-button d-flex justify-content-between active" data-task-index="0" data-task-id="33278" style="text-decoration: none; padding: 10px; margin-bottom: 5px; border-radius: 4px; cursor: pointer; background-color: #f0f0f0; border-left: 3px solid #dc3545;" role="button">
            <div class="task-title-list">
              0. <code>Define User Stories and Mockups</code>
            </div>
            <div class="d-flex ml-2 align-center">
              

            </div>
          </div>
          <div class="task-button d-flex justify-content-between" data-task-index="1" data-task-id="33279" style="text-decoration: none; padding: 10px; margin-bottom: 5px; border-radius: 4px; cursor: pointer; " role="button">
            <div class="task-title-list">
              1. <code>Design System Architecture</code>
            </div>
            <div class="d-flex ml-2 align-center">
              

            </div>
          </div>
          <div class="task-button d-flex justify-content-between" data-task-index="2" data-task-id="33280" style="text-decoration: none; padding: 10px; margin-bottom: 5px; border-radius: 4px; cursor: pointer; " role="button">
            <div class="task-title-list">
              2. <code>Define Components, Classes, and Database Design</code>
            </div>
            <div class="d-flex ml-2 align-center">
              

            </div>
          </div>
          <div class="task-button d-flex justify-content-between" data-task-index="3" data-task-id="33281" style="text-decoration: none; padding: 10px; margin-bottom: 5px; border-radius: 4px; cursor: pointer; " role="button">
            <div class="task-title-list">
              3. <code>Create High-Level Sequence Diagrams</code>
            </div>
            <div class="d-flex ml-2 align-center">
              

            </div>
          </div>
          <div class="task-button d-flex justify-content-between" data-task-index="4" data-task-id="33282" style="text-decoration: none; padding: 10px; margin-bottom: 5px; border-radius: 4px; cursor: pointer; " role="button">
            <div class="task-title-list">
              4. <code>Document External and Internal APIs</code>
            </div>
            <div class="d-flex ml-2 align-center">
              

            </div>
          </div>
          <div class="task-button d-flex justify-content-between" data-task-index="5" data-task-id="33283" style="text-decoration: none; padding: 10px; margin-bottom: 5px; border-radius: 4px; cursor: pointer; " role="button">
            <div class="task-title-list">
              5. <code>Plan SCM and QA Strategies</code>
            </div>
            <div class="d-flex ml-2 align-center">
              

            </div>
          </div>
          <div class="task-button d-flex justify-content-between" data-task-index="6" data-task-id="33284" style="text-decoration: none; padding: 10px; margin-bottom: 5px; border-radius: 4px; cursor: pointer; " role="button">
            <div class="task-title-list">
              6. <code>Deliverable: Technical Documentation</code>
            </div>
            <div class="d-flex ml-2 align-center">
              

                <strong class="ml-2 text-danger" style="font-size: 14px; min-width: 50px; text-align: right;">
                  0/40
                </strong>
            </div>
          </div>
      </div>
    </div>
  </div>





</div>



      </article>
    </main>
      <div class="modal fade" id="search-modal" tabindex="-1" role="dialog" aria-labelledby="search-modal-label">
    <div class="modal-dialog modal-md">
        <div class="modal-content">
            <div class="modal-header">
                <div id="search-bar-container">
    <input id="search-bar" type="text" name="hbtn-search-bar" placeholder="✨Start search by typing in this field✨">
</div>

            </div>
            <div class="modal-body">
                <div id="modal-spinner" class="spinner gap">
                    <div class="bounce1"></div>
                    <div class="bounce2"></div>
                    <div class="bounce3"></div>
                </div>
                <div id="search-results-container">
</div>

            </div>
        </div>
    </div>
</div>

      <div class="modal fade" id="markdownGuideModal" tabindex="-1" role="dialog" aria-labelledby="markdownGuideModalLabel" aria-hidden="true">
  <div class="modal-dialog modal-md">
    <div class="modal-content">
        <div class="modal-header">
          <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">×</span></button>
          <h4 class="modal-title">Markdown Guide</h4>
        </div>
        <div class="modal-body">
            <h4>Emphasis</h4>
<pre>**<strong>bold</strong>**
*<em>italics</em>*
~~<strike>strikethrough</strike>~~</pre>
<h4>Headers</h4>
<pre># Big header
## Medium header
### Small header
#### Tiny header</pre>
<h4>Lists</h4>
<pre>* Generic list item
* Generic list item
* Generic list item

1. Numbered list item
2. Numbered list item
3. Numbered list item</pre>
<h4>Links</h4>
<pre>[Text to display](http://www.example.com)</pre>
<h4>Quotes</h4>
<pre>&gt; This is a quote.
&gt; It can span multiple lines!</pre>
<h4>Images</h4>
<p>CSS style available: <code>width, height, opacity</code></p>
<pre>![](http://www.example.com/image.jpg)
![](http://www.example.com/image.jpg | width: 200px)
![](http://www.example.com/image.jpg | height: 124px | width: 80px | opacity: 0.6)
</pre>
<h4>Tables</h4>
<pre>| Column 1 | Column 2 | Column 3 |
| -------- | -------- | -------- |
| John     | Doe      | Male     |
| Mary     | Smith    | Female   |

<em>Or without aligning the columns...</em>

| Column 1 | Column 2 | Column 3 |
| -------- | -------- | -------- |
| John | Doe | Male |
| Mary | Smith | Female |
</pre>
<h4>Displaying code</h4>
<pre>`var example = "hello!";`

<em>Or spanning multiple lines...</em>

```
var example = "hello!";
alert(example);
```</pre>
        </div>
    </div>
  </div>
</div>

      <script>
        (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
        (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
        m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
        })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

          ga('create',
            'UA-67152800-6',
            'auto', {
              userId: '14651'
            }
          );

        ga('send', 'pageview');

        $(document).ready(function() {
          ga(function(tracker) {
            var clientId = tracker.get('clientId');
            $('.ga-client-id').val(clientId);
          });
        });
      </script>
      
        <div id="clippyAssistant" data-id="14651" data-firstname="Maeva" data-batch-number="C#30" data-lastname="Galiano" data-slack-id="" data-is-staff="false" data-location="Holberton Virtual Campus, France" data-project-id="3391" data-location-white-label="false">
        <div class="chat-container" id="chat-container">
            <div class="chat-header" style="cursor: default;">
                <div>
                    <i id="resize-handle" class="fa fa-expand expand-icon"></i>
                    <i id="close-handle" class="fa fa-times expand-icon"></i>
                </div>

                <span class="chat-header-title">
                    <div class="mode-tabs">
                        <button class="mode-tab active" id="clippyModeAssistant">
                            <div class="mode-tab-content">
                                <img height="20" width="20" src="https://clippy.hbtn.io/static/client/images/dt.png" alt="Deep Thought" class="mode-tab-icon">
                                <span class="mode-tab-label">AI</span>
                            </div>
                        </button>
                        <button class="mode-tab" id="clippyModeConnectedUsers">
                            <div class="mode-tab-content">
                                <i class="fa fa-users"></i>
                                <span class="mode-tab-label">People</span>
                            </div>
                        </button>
                        <button class="mode-tab" id="clippyModeTour" style="display: none;">
                            <div class="mode-tab-content">
                                <i class="fa fa-magic"></i>
                                <span class="mode-tab-label">Tour</span>
                            </div>
                        </button>
                        <button class="mode-tab" id="clippyModeReport" style="display: none;">
                            <div class="mode-tab-content">
                                <i class="fa fa-flag"></i>
                                <span class="mode-tab-label">Report</span>
                            </div>
                        </button>
                    </div>
                </span>
                <div id="chat-controls-container-available">
                    <i class="fa fa-question-circle clippy-icon-header"></i>
                    <div class="toggle-container">
                        <label class="form-switch">
                            <input type="checkbox" id="chatUserHelpAvailable">
                            <i></i>
                        </label>
                    </div>
                </div>
            </div>
            <div id="peers-subtabs" class="peers-subtabs" style="display: none;">
                <button class="subtab active" id="myCohort">
                    C#30
                </button>
                <button class="subtab" id="peersOnProject">
                    Peers on project
                </button>
                <button class="subtab" id="happyToHelp">
                    Project finishers
                </button>
                <button class="subtab" id="staff">
                    Staff
                </button>
            </div>
            <div id="chatbox" class="chatbox">
                <div id="chat-messages" class="chat-messages"><div class="chat-message assistant"><p>Welcome to the chat! Type a message to get started.
</p></div></div>
                <div id="available-users" class="available-users" style="display: none;"></div>
            </div>
            <div id="chat-inputs">
                <div id="chat-input-container">
                    <textarea class="chat-textarea" id="chatUserInput" rows="1" placeholder="Message Clippy Assistant"></textarea>
                </div>
                <div id="chat-controls-container">
                    <div id="chat-controls-container-left">
                        <i class="fa fa-archive clippy-icon clippy-icon-border" id="chatUserArchiveDiscussion"></i>
                        
                    </div>
                    
                    <div id="chat-controls-container-right">
                        <i class="fa fa-arrow-down clippy-icon clippy-icon-border" id="scrollToBottomBtn"></i>
                        <i class="fa fa-arrow-up clippy-icon clippy-icon-background" id="chatUserSendMessage"></i>
                    </div>
                </div>
            </div>
            
            <div id="report-form" class="report-form" style="display: none;">
                <div class="report-type-container">
                    <label for="reportType" class="report-label">What type of issue are you reporting?</label>
                    <select id="reportType" class="report-type-select">
                        <option value="" disabled="" selected="">Select issue type...</option>
                        <option value="project">Project</option>
                        <option value="checker">Checker</option>
                        <option value="container">Container</option>
                        <option value="personal">Personal</option>
                        <option value="other">Other</option>
                    </select>
                </div>
                <div class="report-description-container">
                    <textarea id="reportDescription" class="report-description" placeholder="Describe the issue..."></textarea>
                </div>
                <div class="report-controls">
                    <button id="submitReport" class="submit-report">
                        <i class="fa fa-paper-plane"></i>
                        Submit Report
                    </button>
                </div>
            </div>
        </div>

        <div id="clippyDiv" href="#" style="display: block;">
            <img id="clippyImg" src="https://clippy.hbtn.io/static/client/images/clippy.png" draggable="false">
            <i id="closeIcon" class="fa fa-chevron-down"></i>
        </div></div>
<script type="module" src="https://clippy.hbtn.io/static/client/js/clippy/app.js"></script>
    


</body></html>
