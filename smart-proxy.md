#Setup

```
git clone https://github.com/martencassel/smart-proxy
cd smart-proxy
git branch -a
git checkout 4917_ad_realmprovider
```

```
gem install radcli
```

```
yum -y install ruby
yum -y install augeas-devel libvirt-devel
bundle
```

# Test
```
rake test
```

# Start
```
cd /home/marten/smart-proxy
ruby ./bin/smart-proxy
```

```
Do basic setup of proxy server at config/settings.yml
```
