as the bartlby-ui XML RPC interface is using a HTTP basic
authenhtication we need a modified version of a XML-RPC package as
it is not RFC compiliant to use http authenthication

example uses: modified version of
[IXRLibrary](http://scripts.incutio.com/xmlrpc/ "http://scripts.incutio.com/xmlrpc/"),
the one wich is shipped with bartlby-ui



should be located in bartlby-ui/IXR\_Library.inc.php
    include_once("IXR_Library.inc.php");
    $client = new IXR_ClientMulticall("http://dev.januschka.com/bartlby-ui/xml_api.php", false, 80, "admin","admin");
    $client->debug=false;
    $client->addCall('bartlby.get_info');    
    $client->query();
    $response = $client->getResponse();
    var_dump($response);

sample output should/will be

    array(1) {
      [0]=>
      array(1) {
        [0]=>
        array(11) {
          ["services"]=>
          int(141)
          ["workers"]=>
          int(4)
          ["current_running"]=>
          int(7)
          ["do_reload"]=>
          int(0)
          ["version"]=>
          string(27) "bartlby-1.2.1b (Ictineo II)"
          ["last_replication"]=>
          int(-1)
          ["startup_time"]=>
          int(1148574898)
          ["downtimes"]=>
          int(5)
          ["sirene_mode"]=>
          int(0)
          ["round_time_sum"]=>
          int(60062566)
          ["round_time_count"]=>
          int(36707)
        }
      }
    }



