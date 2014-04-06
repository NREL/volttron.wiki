DOCUMENTATION STATUS
--------------------

Agents
------

` ActuatorAgent`
`  actuator`
`   agent`
`    ActuatorAgent(config_path, **kwargs): No Code Documentation`
`     class Agent(PublishMixin, BaseAgent): OK Code Documentation`
`     setup_heartbeats(self):  No Code Documentation`
`     heartbeat_factory(self, point, actuator):  No Code Documentation`
`     setup_schedules(self):  No Code Documentation`
`     schedule_factory(self, point, schedule, rule_set):  No Code Documentation`
`     handle_get(self, topic, headers, message, match):  No Code Documentation`
`     handle_set(self, topic, headers, message, match):  No Code Documentation`
`     set_lock(self, lockkey, requester):  No Code Documentation`
`     check_lock(self, lockkey, requester, ignore_timeout=False):  No Code Documentation`
`     handle_lock_get(self, topic, headers, message, match):  No Code Documentation`
`     handle_lock_release(self, topic, headers, message, match):  No Code Documentation`
`     get_headers(self, requester=None, time=None):  No Code Documentation`
`     process_smap_request_result(self, request, point, requester):  No Code Documentation`
`     push_result_topic_pair(self, prefix, point, headers, *args):  No Code Documentation`

`ArchiverAgent              `
`       archiver            `
`           agent       `
`               build_paths(path, result_data, timeseries, delim='/'):  No Code Documentation`
`                ArchiverAgent(config_path, **kwargs):  No Code Documentation`
`                get_config(name):  No Code Documentation`
`                 class Agent(PublishMixin, BaseAgent): No Code Documentation`
`                 def handle_request(self, topic, headers, message, matched): No Code Documentation`
`                     def handle_full_request(self, topic, headers, message, matched): No Code Documentation`
`ExampleControlAgent                `
`   controller          `
`       agent       `
`           ControllerAgent(config_path, **kwargs): No Code Documentation`
`               get_config(name): No Code Documentation`
`                class Agent(PublishMixin, BaseAgent): Good Code Documentation`
`                def change_coolspeed(self): OK Code Documentation`
`                def on_outside_temp(self, topic, headers, message, match): OK Code Documentation`
`                def on_lock_result(self, topic, headers, message, match): OK Code Documentation`
`                def on_set_result(self, topic, headers, message, match): OK Code Documentation`

`ListenerAgent              `
`   listener            `
`       agent       `
`           class ListenerAgent(PublishMixin, BaseAgent): Good Code Documentation   `
`               setup(self): OK Code Documentation`
`                                on_match(self, topic, headers, message, match): OK Code Documentation`
`                publish_heartbeat(self): Good Code Documentation`
`voltron                                        `
`   lite                                    `
`       agent                               `
`           base                            `
`               remove_matching(test, items): Good Code Documentation`
`                periodic(period, *args, **kwargs): Good Code Documentation`
`                iter_periodics(obj): OK Code Documentation`
`                class AgentBase(object): OK Code Documentation`
`                class BaseAgent(AgentBase): Good Code Documentation`
`                    closed(self): OK Code Documentation`
`                    run(self): Good Code Documentation`
`                    _setup_periodics(self): No Code Documentation`
`                    setup(self): Good Code Documentation`
`                    finish(self): Good Code Documentation`
`                    loop(self): Good Code Documentation`
`                    step(self, timeout=None, block=False): Good Code Documentation`
`                    poll(self, timeout=None): Good Code Documentation`
`                    handle_message(self, block=False): Good Code Documentation`
`                    subscribe(self, prefix, callback=None, test=None): Good Code Documentation`
`                    unsubscribe(self, handler_id, prefix=None): Good Code Documentation`
`                    unsubscribe_all(self, prefix): Good Code Documentation`
`                    schedule(self, time, event): Good Code Documentation`
`                    timer(self, interval, function, *args, **kwargs): Good Code Documentation`
`                    periodic_timer(self, period, function, *args, **kwargs): Good Code Documentation`
`                class PublishMixin(AgentBase): Good Code Documentation`
`                    _setup(self, publish_address): No Code Documentation`
`                    ping_back(self, callback, timeout=None, period=1): No Code Documentation`
`                    publish(self, topic, headers, *msg_parts, **kwargs): OK Code Documentation`
`                    publish_json(self, topic, headers, *msg_parts, **kwargs): OK Code Documentation`
`                    publish_ex(self, topic, headers, *msg_tuples, **kwargs): OK Code Documentation`
`                    `
`           cron                                        `
`               _split_range(string): Good Code Documentation`
`                _convert_item(item, default, translate=None): Good Code Documentation`
`                _convert_range(rng, minimum, maximum, translate=None): Good Code Documentation`
`                _coallesce_ranges(fieldname, ranges, minimum, maximum, translate=None): OK Code Documentation`
`                _translate_month(month, pos): OK Code Documentation`
`                _translate_weekday(weekday, pos): OK Code Documentation`
`                parse_cron_string(cron_string): No Code Documentation`
`                schedule(cron_string, start=None, stop=None): Good Code Documentation`
`            `
`                                                   `
`           green                                       `
`               class Timeout(Exception): OK Code Documentation`
`                sleep(timeout, create_timer): OK Code Documentation`
`                class WaitQueue(object): OK Code Documentation`
`                    wait(self, timeout=None): Good Code Documentation`
`                    notify_all(self, data): OK Code Documentation`
`                    notify(self, data, n=1): OK Code Documentation`
`                    kill_all(self): OK Code Documentation`
`                                                    `
`           matching                                        `
`               iter_match_tests(obj): Good Code Documentation`
`                match_test(prefix, test=None): Good Code Documentation`
`                _regex_split(pattern): Good Code Documentation`
`                _test_regex(pattern): OK Code Documentation`
`                test_regex(pattern): OK Code Documentation`
`                match_regex(pattern): OK Code Documentation`
`                _translate(pattern): OK Code Documentation`
`                _split_glob(pattern): OK Code Documentation`
`                test_glob(pattern): Good Code Documentation`
`                match_glob(pattern): OK Code Documentation`
`                test_exact(topic, matched): OK Code Documentation`
`                match_exact(topic): OK Code Documentation`
`                    match_start(prefix): OK Code Documentation`
`                test_end(suffix): OK Code Documentation`
`                match_end(suffix, prefix): OK Code Documentation`
`                    test_contains(substring): OK Code Documentation`
`                match_contains(substring, prefix): OK Code Documentation`
`                test_subtopic(subtopic, max_levels=None): OK Code Documentation`
`                match_subtopic(prefix, subtopic, max_levels=None): OK Code Documentation`
`                match_all(func): OK Code Documentation`
`                match_headers(required_headers): Good Code Documentation`
`                `
`                                                   `
`           multithreading                                      `
`               class Timeout(Exception): OK Code Documentation`
`                class WaitQueue(object): OK Code Documentation`
`                    wait(self, timeout=None): Good Code Documentation`
`                    _wait(self, timeout=None): No Code Documentation`
`                    notify_all(self, data): OK Code Documentation`
`                    notify(self, data, n=1): OK Code Documentation`
`                                                    `
`           sched                                       `
`               class Event(object): OK Code Documentation`
`                    cancel(self): OK Code Documentation`
`                class RecurringEvent(Event): No Code Documentation`
`                class Queue(object): No Code Documentation`
`                    schedule(self, time, event): No Code Documentation`
`                    execute(self, time): No Code Documentation`
`                    delay(self, time): No Code Documentation`
`                                                    `
`           utils                                       `
`               _repl(match): Good Code Documentation`
`                strip_comments(string):  Good Code Documentation`
`                load_config(config_path): OK Code Documentation`
`                run_agent(cls, subscribe_address=None, publish_address=None, config_path=None, **kwargs): Good Code Documentation`
`                start_agent_thread(cls, **kwargs): Good Code Documentation`
`                class ArgumentParser(argparse.ArgumentParser): No Code Documentation`
`                    parse_args(self, *args, **kwargs): No Code Documentation`
`                isapipe(fd): No Code Documentation`
`                default_main(agent_class, description, argv=sys.argv, parser_class=ArgumentParser, **kwargs): OK Code Documentation`
`                class SyslogFormatter(logging.Formatter): No Code Documentation`
`                    format(self, record): No Code Documentation`
`                class JsonFormatter(logging.Formatter): No Code Documentation`
`                    format(self, record): No Code Documentation`
`                class AgentFormatter(logging.Formatter): No Code Documentation`
`                    composite_name(self, record): No Code Documentation`
`                    format(self, record): No Code Documentation`
`                setup_logging(level=logging.DEBUG): No Code Documentation`
`                    `
`       messaging                                       `
`           headers: OK Code Documentation                              `
`                                               `
`           socket                                  `
`               class Headers(collections.MutableMapping): OK Code Documentation`
`                    def dict(self): OK Code Documentation`
`                    def iteritems(self): No Code Documentation`
`                class Socket(zmq.Socket): OK Code Documentation`
`                    recv_message(self, flags=0): OK Code Documentation`
`                    recv_message_ex(self, flags=0): Good Code Documentation`
`                    send_message(self, topic, headers, *msg_parts, **kwargs): Good Code Documentation`
`                    send_message_ex(self, topic, headers, *msg_tuples, **kwargs): Good Code Documentation`
`                                                `
`           topics: Good Code Documentation                             `
`                                               `
`           utils                                   `
`               def normtopic(topic): OK Code Documentation`
`                class TopicFormatter(Formatter): Good Code Documentation`
`                    _vformat(self, format_string, args, kwargs, used_args, recursion_depth): No Code Documentation`
`                    check_unused_args(self, used_args, args, kwargs): No Code Documentation`
`                class Topic(unicode): No Code Documentation`
`                    def format(self, **kwargs): No Code Documentation`
`                    def vformat(self, kwargs): No Code Documentation`
`                                                `
`               class Header(str):Good Code Documentation`
`                                `

SUGGESTIONS
-----------

Demonstration/Example Agent:

Fake Device:

`   Have example agent access using Actuator Agent. `
`    Publish data to SMAP using ZMQ messages (topic: datalogger/log).`
`       Send messages to Logger Agent.`
`   Use scheduler to schedule a task on fake device.`
`   `
`   `

Example Agent:

`   Holds and locks fake device.`
`       Fails if Actuator Agent already has it.`
`   Coordinate with Actuator agent (see ActuatorAgentProgrammingNotes on wiki).`

**\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\***

Link between RTU code and wiki site.

`   Use wiki URLs to link Python code to relevant wiki page and location. `
`    Copy source code directly onto wiki and link to descriptions.`

`   `**`A` `picture` `is` `worth` `a` `thousand` `words`**`:`
`               Create action/relationship example diagrams which show the connections between agents, devices, `
`       and storage.  Label the actions on the system with the Python functions performing those actions, and `
`       number them in chronological sequence.  This will probably require the labeled diagrams to be created `
`       in diagramming software (Visio, etc), exported as an image file, and pasted onto the wiki page.`
