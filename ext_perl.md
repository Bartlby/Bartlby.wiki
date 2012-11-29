as the bartlby-ui XML RPC interface is using a HTTP basic
authenhtication we need a modified version of a XML-RPC package as
it is not RFC compiliant to use http authenthication

example uses:
[http://search.cpan.org/\~kmacleod/Frontier-RPC-0.07b4/lib/Frontier/Client.pm](http://search.cpan.org/~kmacleod/Frontier-RPC-0.07b4/lib/Frontier/Client.pm "http://search.cpan.org/~kmacleod/Frontier-RPC-0.07b4/lib/Frontier/Client.pm")

**Bartlby.pm**

    package Bartlby;
     
    use base Frontier::Client; 
     
     
    sub call {
        my $self = shift;
     
        my $text = $self->{'enc'}->encode_call(@_);
     
        if ($self->{'debug'}) {
            print "---- request ----\n";
            print $text;
        }
     
        $self->{'rq'}->content($text);
     
     
        $self->{'rq'}->authorization_basic($self->{'user'}, $self->{'pass'});
        my $response = $self->{'ua'}->request($self->{'rq'});
     
        if (!$response->is_success) {
            return -1;
        }
     
        my $content = $response->content;
     
        if ($self->{'debug'}) {
            print "---- response ----\n";
            print $content;
        }
     
        my $result = $self->{'enc'}->decode($content);
     
        if ($result->{'type'} eq 'fault') {
     
            return $result;
            #die "Fault returned from XML RPC Server, fault code " . $result->{'value'}[0]{'faultCode'} . ": "
            #    . $result->{'value'}[0]{'faultString'} . "\n";
        }
     
        return $result->{'value'}[0];
     
     
    }
     
     
    sub dump {
        my $self = shift;
        print STDERR Data::Dumper->Dump([$self], [$a]);   
    }
     
     
    1;

and a simple usage example could be:

    #!/usr/bin/perl
    use Bartlby;
    use Data::Dumper;
     
    $btl = new Bartlby(
                "url" => "http://dev.januschka.com/bartlby-ui/xml_api.php",
                "user" => "admin",
                "pass" => "admin",
                "debug" => 0
                );
    $result = $btl->call("bartlby.get_info");
     
    if ($result eq -1) {
        print "Request failed (maybe authenthication)\n";  
        exit(1);
    }
    if ($result->{'type'} eq "fault") {
        print "catched a fault: " . $result->{'value'}[0]{'faultCode'} . " msg:" . $result->{'value'}[0]{'faultString'} . "\n";
        exit(1);
    }
     
    foreach $k (keys %$result) {
        print "key: " . $k . " value => '" . ${$result}{$k} . "'\n";  
    }

sample output should/will be:

    devcenter:/storage/SF.NET/BARTLBY/bartlby-perl# perl test.pl
    key: downtimes value => '5'
    key: version value => 'bartlby-1.2.1b (Ictineo II)'
    key: workers value => '4'
    key: services value => '141'
    key: sirene_mode value => '0'
    key: round_time_count value => '36387'
    key: current_running value => '16'
    key: last_replication value => '-1'
    key: do_reload value => '0'
    key: startup_time value => '1148574898'
    key: round_time_sum value => '59657677'
    devcenter:/storage/SF.NET/BARTLBY/bartlby-perl#



