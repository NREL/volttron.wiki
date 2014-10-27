To show the use case for mobility the Ping Pong Agent has been developed.  This is a simple agent that shows the moving of an agent from one platform to another.  The agent will update a "count" file each time it moves to demonstrate the carrying of data along the agents journey.  This agent code is available in the [Agents/PingPongAgent](https://github.com/VOLTTRON/volttron/tree/2.x/Agents/PingPongAgent) directory of the Volttron platform.  

**NOTE In order for this agent to be successfully used the platform must have enabled the [Volttron Restricted](Volttron-Restricted) package.**

##Configuration
The ping pong agent requires hosts and how often a request to move should be sent.  This configuration file is added to whl file before being installed.

    config.json
    {
        "hosts": ["127.0.0.1", "127.0.1.1"],
        "period": 5
    }

For completeness I include the full file below in chunks for clarity of describing the whole agent.

    import errno
    import logging
    import os
    import sys
    
    from volttron.platform.agent import BaseAgent, PublishMixin, periodic
    from volttron.platform.agent import utils, matching
  
    utils.setup_logging()
    _log = logging.getLogger(__name__)
  
    def PingPongAgent(config_path, **kwargs):
        '''Agent to demonstrate agent-initiated mobility.
  
        The agent periodically calculates the next host to visit from the
        hosts list specified in the config file and requests a move.
        '''
            
        config = utils.load_config(config_path)
        period = config.get('period', 30)
        hosts = config['hosts']
        uuid = os.environ['AGENT_UUID']
        
        class Agent(PublishMixin, BaseAgent):

Handle failed move requests from the service bus

            @matching.match_glob('platform/move/reply/' + uuid)
            def on_move_fail(self, topic, headers, message, match):
                error, = message
                _log.error('attempt to move %s failed: %s', uuid, error)

Uses a handy periodic decorator to specify that this method should be called over and over again.  Each time the 'move' function is called the 'count' file is updated and a request to go to a different host is sent.  If the request is accepted and the agent is moved then the agent will be shutdown and removed from the current platform.
     
            @periodic(period)
            def move(self):
                count = 0
                try:
                    file = open('count', 'r')
                except IOError as exc:
                    if exc.errno != errno.ENOENT:
                        _log.error('error opening count file: %s', exc)
                        return
                else:
                    try:
                        count = int(file.read().strip())
                    except ValueError:
                        count = 0
                host = hosts[count % len(hosts)]
                with open('count', 'w') as file:
                    file.write(str(count + 1))

This is where the agent requests the platform to move if this move is successful the agent.

                self.publish('platform/move/request/' + uuid, {}, host)
        Agent.__name__ = 'PingPongAgent'
        return Agent(**kwargs)
 
Describe the agent to the platform.

    def main(argv=sys.argv):
        '''Main method called by the eggsecutable.'''
        try:
            utils.default_main(PingPongAgent,
                               description='Example VOLTTRON™ mobility agent',
                               argv=argv)
        except Exception as e:
            _log.exception('unhandled exception')

    if __name__ == '__main__':
        # Entry point for script
        try:
            sys.exit(main())
        except KeyboardInterrupt:
            pass
