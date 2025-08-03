# 准备工作
下载预训练参数存入*pretrained_networks*目录下，之后运行

---
python tracking/create_default_local_file.py --workspace_dir . --data_dir ./data --save_dir ./output
---
来在*lib/train/admin/*
以及
*lib/test/evaluation/*
下生成**local.py**文件，这个文件用来保存一些环境变量（如一些数据集的路径，预训练模型的路径等）
# 训练
虽然入口文件是**tracking/train.py**，但是在这个文件中会补齐一些参数之后，调用python命令进入真正的训练文件**lib/train/run_training.py**
## lib/train/runtrain.py
首先<mark>settings = ws_settings.Settings()</mark>语句会把有关于train的**local.py**文件读入到setting.env中，之后添加1个属性project_path=train/odtrack/baseline，总之就是保存各种路径和配置到setting变量中。其中，命令行传入参数的script和config用于指定experiments文件夹下的二级目录和yaml文件名。那之后会调用**lib/train/train_script.py**中的run方法，并传入setting
## train_script.py
进入run函数，导入**config/odtrack/config.py**文件，这个文件里的cfg属性保存里模型的配置如backbone，head，使用哪些数据集，使用的比例等等。。但是这个配置不是最终配置，程序会调用<mark>config_module.update_config_from_file(settings.cfg_file)</mark>函数对那个配置文件进行更新，以得到最终的配置文件。需要注意的是config.py和baseline.yaml的各个键都要相同，不能有些键只有baseline.yaml有而config.py中没有

然后更新<mark>setting</mark>，但是只更新一些不重要的东西，并不涉及模型架构，模型架构依然在cfg里。然后建立log文件**output/logs/xxx.log**

然后进入<mark>loader_train, loader_val = build_dataloaders(cfg, settings)</mark>开始构建dataloader
## base_function.py
首先需要做数据增强，具体方法是初始化初始化三个Tramsform类，**transform_joint**，**transform_train**，**transform_valid**分别代表train和val都要做的增强，仅train要做的增强，仅val需要做的增强。joint对应的是依概率p转为灰度图和随机水平翻转。train对应的是toTensor_and_jitter（抖动），随机水平翻转并标准化，最后再标准化，val对应的是标准化。然后根据上面的设置和配置文件中的设置，例如设置经过处理后图片的尺寸是多少这样的，初始化一个图像处理类**STARKProcessing**现在还只是初始化这个类，还没有真正开始处理图片
---
transform_joint = tfm.Transform(tfm.ToGrayscale(probability=0.05),
                                    tfm.RandomHorizontalFlip(probability=0.5))

    transform_train = tfm.Transform(tfm.ToTensorAndJitter(0.2),
                                    tfm.RandomHorizontalFlip_Norm(probability=0.5),
                                    # tfm.RandomHorizontalFlip(probability=0.5),
                                    tfm.Normalize(mean=cfg.DATA.MEAN, std=cfg.DATA.STD))

    transform_val = tfm.Transform(tfm.ToTensor(),
                                  tfm.Normalize(mean=cfg.DATA.MEAN, std=cfg.DATA.STD))

    # The tracking pairs processing module
    output_sz = settings.output_sz
    search_area_factor = settings.search_area_factor

    data_processing_train = processing.STARKProcessing(search_area_factor=search_area_factor,
                                                       output_sz=output_sz,
                                                       center_jitter_factor=settings.center_jitter_factor,
                                                       scale_jitter_factor=settings.scale_jitter_factor,
                                                       mode='sequence',
                                                       transform=transform_train,
                                                       joint_transform=transform_joint,
                                                       settings=settings)
---
然后设置采样方式，模板和搜索区域个数，和train_cls（用于判断本次训练是否需要训练模型让它知道目标的类别，通常为false，因为跟踪没必要知道他是什么类）.然后初始化一个采样器，因为从数据集中取数据来训练是随机地从数据集中取的，这个采样器继承了**torch.utils.data.Dataset**也可以算成是一个数据集了。一般来说，一个数据集实现一个普通的__getitem__方法，然后再设计一个采样器从里面采样。但是这里它直接把采样的逻辑放在__getitem__方法里了，每次调用__getitem__方法，无论传入的下标是什么，它都返回随机采样的图片数据。<mark>在这里对源代码做了一些修改，因为coco数据集的路径不对。在/home/host/Steam/ODTrack/lib/train/dataset/coco_seq.py中的init函数里，把下面两句话做了修改</mark>。原来在最前面还要多一个image文件夹，但是因为小梅师姐的原因，这个文件夹消失了

---
        self.img_pth = os.path.join(root, '{}{}/'.format(split, version))
---
然后<mark>train_sampler = DistributedSampler(dataset_train) if settings.local_rank != -1 else None</mark>这句话用于分布式训练，假如说单卡跑的话就没啥事了。之后开始初始化dataloader。
---
loader_train = LTRLoader('train', dataset_train, training=True, batch_size=cfg.TRAIN.BATCH_SIZE，
shuffle=shuffle,num_workers=cfg.TRAIN.NUM_WORKER, drop_last=True, stack_dim=1, sampler=train_sampler)
---
在LTRLoader里面主要完成的事情是确定**collate_fn**函数。按照dim=1把一个batch的数据stack起来。然后返回**train_script.py**.

## train_script.py
得到dataloader之后，开始通过<mark>net = build_odtrack(cfg)</mark>利用cfg来构建ODTrack网络。

## odtrack.py
进builde_odtrack函数后，先确定预训练参数权重路径以及主干网络。由如下语句构建主干网络
---
    elif cfg.MODEL.BACKBONE.TYPE == 'vit_base_patch16_224_ce':
        backbone = vit_base_patch16_224_ce(pretrained, drop_path_rate=cfg.TRAIN.DROP_PATH_RATE,
                                           ce_loc=cfg.MODEL.BACKBONE.CE_LOC,
                                           ce_keep_ratio=cfg.MODEL.BACKBONE.CE_KEEP_RATIO,
                                           add_cls_token=cfg.MODEL.BACKBONE.ADD_CLS_TOKEN,
                                           )
---
{}
    在这里面初始化一个vit_ce类（带早期候选消除模块的ostrack，其中主干网以及预训练参数都已经初始化好）并且那个类继承的父类的父类继承了nn.Module。之后确定hidden_dim=768(即一个图像token是768维，这个非常重要)。之后确定了一个参数<mark>patch_start_index = 1</mark>,因为默认是添加了cls token的，所以我们确定index从1开始，把0（cls token忽略掉）。然后开始微调模型<mark>backbone.finetune_track(cfg=cfg, patch_start_index=patch_start_index)</mark>共调整了以下东西（*lib/models/odtrack/base_backbone.py*）。后面还有添加位置编码的操作

---
        search_size = to_2tuple(cfg.DATA.SEARCH.SIZE)       #搜索区域分辨率 384
        template_size = to_2tuple(cfg.DATA.TEMPLATE.SIZE)   #模板分辨率 192
        new_patch_size = cfg.MODEL.BACKBONE.STRIDE          #patch大小 16

        self.cat_mode = cfg.MODEL.BACKBONE.CAT_MODE         #cat_model 'direct'
        self.return_inter = cfg.MODEL.RETURN_INTER          #return_inter False
        self.return_stage = cfg.MODEL.RETURN_STAGES         #return_stage []
        self.add_sep_seg = cfg.MODEL.BACKBONE.SEP_SEG       #分割相关 False
---


之后开始构建head<mark>box_head = build_box_head(cfg, hidden_dim)</mark>(*lib/models/layers/head.py*).由于我们的预测头选择了'CENTER',即通过卷积的形式预测三个分支分别是，类别分数，偏移和宽高。

---
        # corner predict inplanes=768,channel=256(这个值在配置里)
        self.conv1_ctr = conv(inplanes, channel, freeze_bn=freeze_bn)
        self.conv2_ctr = conv(channel, channel // 2, freeze_bn=freeze_bn)
        self.conv3_ctr = conv(channel // 2, channel // 4, freeze_bn=freeze_bn)
        self.conv4_ctr = conv(channel // 4, channel // 8, freeze_bn=freeze_bn)
        self.conv5_ctr = nn.Conv2d(channel // 8, 1, kernel_size=1)

        # size regress
        self.conv1_offset = conv(inplanes, channel, freeze_bn=freeze_bn)
        self.conv2_offset = conv(channel, channel // 2, freeze_bn=freeze_bn)
        self.conv3_offset = conv(channel // 2, channel // 4, freeze_bn=freeze_bn)
        self.conv4_offset = conv(channel // 4, channel // 8, freeze_bn=freeze_bn)
        self.conv5_offset = nn.Conv2d(channel // 8, 2, kernel_size=1)

        # size regress
        self.conv1_size = conv(inplanes, channel, freeze_bn=freeze_bn)
        self.conv2_size = conv(channel, channel // 2, freeze_bn=freeze_bn)
        self.conv3_size = conv(channel // 2, channel // 4, freeze_bn=freeze_bn)
        self.conv4_size = conv(channel // 4, channel // 8, freeze_bn=freeze_bn)
        self.conv5_size = nn.Conv2d(channel // 8, 2, kernel_size=1)
---


之后传入ODTrack类来搭建最终的形态的model。其中，token_len用于指定在网络过程传递时间query时，用于传递时间信息的query的数量，原文中是用一个query来传，所以是1，并且在ODTrack的类初始化函数中初始化了一个<mark>self.track_query = None</mark>,就是时间query


---
        model = ODTrack(
                backbone,
                box_head,
                aux_loss=False,
                head_type=cfg.MODEL.HEAD.TYPE,
                token_len=cfg.MODEL.BACKBONE.TOKEN_LEN,
            )
---


得到model后，返回train_script.py,其中刚刚得到的mdel被赋值给net变量，然后在后面初始化一个ODTrackActor类，这个类主要是用来具体跑训练的。可以看出初始化这个类时，传入了网络，loss。


---
    objective = {'giou': giou_loss, 'l1': l1_loss, 'focal': focal_loss, 'cls': BCEWithLogitsLoss()}
    loss_weight = {'giou': cfg.TRAIN.GIOU_WEIGHT, 'l1': cfg.TRAIN.L1_WEIGHT, 'focal': 1.0, 'cls': 1.0}
    actor = ODTrackActor(net=net, objective=objective, loss_weight=loss_weight, settings=settings, cfg=cfg)
---

## odtrack.py Actor类就是模拟测试时的东西，在里面计算损失并调用net
在ODTrackActor类中的__call__方法调用了ODTrackActor类的forward函数，而在那个forward函数中，它调用了net的__call__方法，并将网络输出的结果用来计算loss，out_dict就是网络输出的东西，值得注意的是，actor里的train方法是用来设置当前的状态是train还是eval的，传入true表示是train状态


---
    def __call__(self, data):

            # forward pass
            out_dict = self.forward_pass(data)
    
            # compute losses
            loss, status = self.compute_losses(out_dict, data)
    
            return loss, status
---
## train_script.py


然后设置优化器和学习率，<mark> optimizer, lr_scheduler = get_optimizer_scheduler(net, cfg, settings)</mark>，在那个get_optimizer函数里将会打印所有的可学习参数并指定优化器、学习率为配置文件中规定的参数（就是两个的第一项）


---
    if cfg.TRAIN.OPTIMIZER == "ADAMW":
           optimizer = torch.optim.AdamW(param_dicts, lr=cfg.TRAIN.LR,
                                         weight_decay=cfg.TRAIN.WEIGHT_DECAY)
       else:
           raise ValueError("Unsupported Optimizer")
       if cfg.TRAIN.SCHEDULER.TYPE == 'step':
           lr_scheduler = torch.optim.lr_scheduler.StepLR(optimizer, cfg.TRAIN.LR_DROP_EPOCH)
       elif cfg.TRAIN.SCHEDULER.TYPE == "Mstep":
           lr_scheduler = torch.optim.lr_scheduler.MultiStepLR(optimizer,
                                                               milestones=cfg.TRAIN.SCHEDULER.MILESTONES,
                                                               gamma=cfg.TRAIN.SCHEDULER.GAMMA)
       else:
           raise ValueError("Unsupported scheduler")
       return optimizer, lr_scheduler
---


最后，再在整个模型外套一个壳，LTRtrainer，把刚刚的优化器和actor统一起来（actor中没有规定优化器是什么）
## ltr_trainer.py 权重的加载和存储，确定优化器，记录训练过程曲线
---
    def __init__(self, actor, loaders, optimizer, settings, lr_scheduler=None, use_amp=False):

           super().__init__(actor, loaders, optimizer, settings, lr_scheduler)
            # Initialize statistics variables
           self.stats = OrderedDict({loader.name: None for loader in self.loaders})
   
           # Initialize tensorboard and wandb
           self.wandb_writer = None
           if settings.local_rank in [-1, 0]:
               tensorboard_writer_dir = os.path.join(self.settings.env.tensorboard_dir, self.settings.   project_path)
               if not os.path.exists(tensorboard_writer_dir):
                   os.makedirs(tensorboard_writer_dir)
               self.tensorboard_writer = TensorboardWriter(tensorboard_writer_dir, [l.name for l in    loaders])
   
               if settings.use_wandb:
                   world_size = get_world_size()
                   cur_train_samples = self.loaders[0].dataset.samples_per_epoch * max(0, self.epoch - 1)
                   interval = (world_size * settings.batchsize)  # * interval
                   self.wandb_writer = WandbWriter(settings.project_path[6:], {}, tensorboard_writer_dir,    cur_train_samples, interval)
   
           self.move_data_to_gpu = getattr(settings, 'move_data_to_gpu', True)
           self.settings = settings
           self.use_amp = use_amp
           if use_amp:
               self.scaler = GradScaler()
              
---

在初始化过程中，主要配置tensorboard和wmdb。之后调用LTRtrainer的train函数，这个函数是继承的别人的，所以去**lib/train/trainers/base_trainer.py**找train函数。在train函数里，调用的关键函数有load_checkpoint(),首次训练找不到checkpoint。因为之前下载的预训练权重不包括head的，checkpoint和预训练权重是不一样的东西。

此外，它继承的base_trainer类的init函数里也有一些操作，在那个init函数里，调用了update_setting（settings）函数用于指定checkpoint的地方。并且在train_script.py里最后一行调用的那个train函数就是base_trainer里的，它在那里面调用load_checkpoint方法加载了训练时的权重。

除此之外，还有trian_epoch()，这里就真正地开始跑了，在这个函数中的，会调用self.cycle_dataset方法，这个方法里是调用了actor的forward方法开始训。forward里面再调用self.net的forward方法，self.net的forward方法再调用self.backbone的forward方法。

# 总结：各个类里面包含了什么
## 数据集
- TrackingSampler:数据集类，实现了nn.dataset
- LTRLoader:dataloader，把数据集类传入它而成，并且在初始化这个类的时候确定了collate_fn
## 模型
- VisionTransformerCE:模型的backbone类，并且在初始化的时候load了预训练权重而成为了一个checkpoint
- CenterPredictor:模型的Head类，这是一个三分支的head头
- ODTrack:传入了上面两个类（backbone和head）而成的类，在它的forward函数里，还自己写了时间query传递的逻辑
## 运行
- ODTrackActor:模型的操作类，传入了模型（ODTrack类）和损失函数，并且在它的forward函数里，会对data数据和模板做一些预处理后调用ODTrack的forward方法
- LTRTrainer:最外层的对模型的包裹，传入了actor和优化器和学习率调整策略,并且初始化了tensorboard和wandb。在训练时时也是调用它的train函数，之后它的train函数调用train_epoch函数再调用cycle_data函数把一个batch的data传入actor的forward方法里，开始训练

## 重要变量
- lib/train/trainers/ltr_trainer.py 86 data
- lib/models/odtrack/vit_ce.py 76 定义了一个cls_token，这个token就是把原始vit的cls_token变成了time_query，在某batch预测完成之后这个query被保留在self里，然后下一个batch时被作为输入传递
- python /home/host/Steam/ODTrack/mytest.py


